# Architecture

```
 your computer                                    the speaker (LS9)
 ─────────────                                    ─────────────────
 lithify (CLI)                                    Cast process manager
   setup · install · update · status …              ├─ stock services (Cast, LibreManager, official Spotify …)
   │                                                ├─ lithify_librespot:
   ├─ build ── Docker builder image                 │     lithify-agent exec-file librespot.args librespot
   │           (armv7 musl, alsa-lib, Rust)         │        └─ exec → librespot  ── Spotify Connect, ALSA, mixer
   │             └─ bundle: librespot, agent,       └─ lithify_agent:
   │                alsa.tar, VERSIONS, SHA256SUMS        lithify-agent run
   │                                                        ├─ watchdog (official Spotify, PCM conflicts,
   ├─ stage ── + settings.default, install.conf,           │   silent starts, fail-fast routes)
   │            process.json (from config.toml)            └─ web page :8090 ── status · tests · updates
   │                                                                 │
   └─ install ── HTTP (LAN) ──────────────► install.sh (console)     │
                                            /lsync/lithify ◄──────────┘ update: companion → install.sh
 lithify serve (companion :8095) ◄──────── web page: check · build · install
```

## Files on the speaker

```
/lsync/lithify/
  librespot            static armv7 binary
  lithify-agent        static armv7 binary (this repository's agent/)
  settings/            settings.conf (the speaker's settings), install.conf, settings.good.conf
                       (the last settings librespot ran well with), alive (when the agent last
                       ran, renewed every 5 minutes: after a reboot it tells how long the
                       speaker was down), board.log (the messages between the speaker and its
                       amplifier board, kept across reboots)
  VERSIONS             what this bundle contains
  SHA256SUMS           checksums of the installed files
  alsa/                alsa-lib configuration for the static librespot (ALSA_CONFIG_DIR)
  cache/               librespot's credentials (Spotify login)
  prev/                the previous version, for rollback
  backup/              the stock /system/chrome/process.json
```

Everything is relative to the directory the agent runs from; `lithify-agent` sets
`ALSA_CONFIG_DIR` for librespot.

librespot downloads every track it plays (and the next one) whole into
`/tmp/lithify-librespot`, a tmpfs of its own (192 MB, emptied whenever librespot starts): the
speaker's `/tmp` is a 32 MB tmpfs that a long track or podcast would fill.

## Settings

`agent/settings.tsv` lists every option (type, default, check, where the page shows it, what
restarts) and `agent/rules.tsv` every check with its message (allowed characters and lengths,
networks that never get a fail-fast route, librespot options extra arguments must not repeat,
ports the speaker's services use). The agent embeds both and serves the page's form from them;
the `lithify` command reads the same files, so the speaker and the computer accept and refuse
alike. Both test suites run the cases in `agent/settings-cases.tsv`; a rule changes in one place. The speaker's values live in `settings/settings.conf` (owned by the services' user,
so the page can write it); `settings/install.conf` holds the computer's address and the speaker's
id. librespot's command line and the agent's options are derived from them at start, so a change
on the page needs only a restart of librespot or the agent.

A bundle carries `settings.default` (config.toml's values) and, only when sent on purpose,
`settings.patch`. `install.sh` has the new agent apply them before anything is replaced:
`settings.default` only when the speaker has no settings yet, the patch on top.

## Install and update

1. The bundle (librespot, the agent, alsa-lib's configuration, `VERSIONS` and `SHA256SUMS`)
   comes from a release (`lithify fetch`) or from `lithify build`. A build takes librespot at the
   commit of its `dev` branch pinned in `versions.toml` and applies the local patches in
   `build/patches/`. It refreshes every dependency (`cargo update`), patches libmdns for the
   speaker's Linux 3.8 (no `SO_REUSEPORT`), and compiles for Cortex-A7 with NEON. The agent's unit
   tests run first, then the agent is cross-compiled. Everything compiles in the Docker builder
   image, and the crates and the compiler's output stay in Docker volumes, so the build is the
   same on Windows, macOS and Linux.
2. `lithify install` stages the bundle for one speaker. It adds `settings.default` (the speaker's
   values from `config.toml`, used only when the speaker has no settings yet), `install.conf` (the
   helper's address and the speaker's id), `settings.patch` when settings are sent on purpose, and
   the service list `process.json`. It then serves these files over HTTP on the LAN while the
   install runs.
3. On the speaker, `install.sh` checks the free space, downloads every file into `new/`, checks
   it against `SHA256SUMS`, gives it its final modes and flushes it, keeps the current version in
   `prev/` (hard links: no extra space) and only then moves the new files in, one rename each. A
   failed step leaves the running version untouched and removes the download.
4. `persist.sh` writes the service list; the speaker reboots only when it changed. Otherwise
   librespot and the agent are restarted.

From the web page the flow is the same, with `lithify serve` staging the files and the agent
running `install.sh` (embedded in the agent at build time) through the local service console. An
update from the page never changes the service list, so it never needs a reboot.

## Removal

`rollback.sh stock purge` puts the stock service list back from `backup/`, but only while the
list still names Lithify: a newer list that a firmware update put in stays. The Cast process
manager starts a stopped program again about two seconds later, so the script first moves
`/lsync/lithify` aside, a folder the process manager cannot start anything from. Only then does
it stop the agent (first, because it would hide the official Spotify again or put its routes
back) and librespot. Next it undoes what they changed while they ran: the fail-fast routes,
librespot's download tmpfs, a hidden official Spotify and the agent's files in `/tmp`. Last it
deletes the folder. The reboot that follows clears the process manager's list in memory.
*Remove Lithify* on the page runs the same script in a session of its own (`setsid`): the script
stops the agent, and with it the agent's console session. The agent follows the script's output
in `/tmp/lithify_uninstall.log` until then. The script restarts the speaker when it is done.

## The agent

`lithify-agent` is a dependency-free Rust program (about 1 MB):

- `exec-file` waits for the network and for Spotify to answer (a minute at most each: without
  them librespot ends at once), restores default signal handling (the process manager starts
  children with `SIGCHLD` ignored, which breaks librespot's event hook), pins librespot's initial
  volume to the current hardware level, points alsa-lib at its configuration, prepares
  librespot's download tmpfs (mounted through the service console when it is missing, resized when
  an older version made it, emptied), closes the descriptors the process manager left open and
  `exec`s librespot;
- `onevent` is librespot's event hook: before librespot opens the audio device it pauses the
  Libre source that still holds it (LUCI protocol, TCP 7777);
- `run` is the watchdog plus the web page. It talks LUCI to follow the speaker's sources and uses
  the service console only for two actions (restarting the official client and
  adding routes).

How it stays light and recovers on its own:

- **One logcat reader** for everything it reads (librespot's and its own lines for the page,
  official Spotify's errors for the silent-start watch, the amplifier board's messages for
  `settings/board.log`). Each reader receives the speaker's whole
  log from logd, and the kernel stops it together with the agent (`PR_SET_PDEATHSIG`); readers an
  older agent left behind are stopped at start.
- **Polling reads one file, not all of /proc**: the last pid of a process is checked first, and
  official Spotify's per-thread counters are read only when the whole process uses enough CPU to
  hold a spinning thread. Routes come from `/proc/net/route`, the address from a UDP socket, slow
  answers (Cast, librespot) are cached for a few seconds: the page's status costs no processes.
- **Settings on trial**: librespot options changed on the page must let librespot run for 20 s
  within 90 s; otherwise librespot's options from the last settings it ran well with
  (`settings/settings.good.conf`, kept once it has run a minute with them) come back by
  themselves – the agent's own (PIN, port) stay. Files are replaced atomically and flushed.
- **librespot that keeps exiting** is slowed down (the wrapper waits longer the more often it
  started lately), its last good settings come back, and when a new version was installed just
  before, the agent rolls back to the previous one. Exits while the speaker has no network, or
  cannot reach Spotify (`could not initialize spirc: Service unavailable`: the internet is down,
  the LAN is up), do not count.
- **librespot health**: a librespot that stops answering on its zeroconf port for three minutes
  (and is not playing) is restarted, then again after 10, 30 and 60 minutes at most. One whose
  connection to Spotify was lost and that has not signed in again within 20 s is restarted too,
  never while it plays and at most every 10 minutes: idle, librespot would otherwise stay on the
  dead session until the next command from an app fails. Lost are the access point (it closed
  the connection, or stopped answering the keep-alive, which librespot logs only with Lithify's
  patch `log-keepalive-loss`) and the dealer, the connection the apps' commands come through,
  until it is back (spirc announcing the device on it again). A loss reported within 10 s of a new
  login is the replaced session's and does not count. While Spotify does not answer (the
  internet is down), the restart waits: a new librespot could not sign in. The page's check
  counts an access point lost and signed in to again as expected.
- **Nothing it starts can hang it**: tools (amixer, iwconfig, df) get a few seconds and are then
  killed, and a call that is stuck in a driver is not made again until it returns (the page gets
  the last answer meanwhile); the volume is read straight from the kernel (one ioctl), amixer is
  the fallback; the watchdog runs at a lower priority than audio (`nice 10`).
- **Firmware shells that spin**: the firmware runs event hooks through `sh -c` (e.g.
  `sh -c LUCI_local 494 StationConnected` after a Wi-Fi reconnect); with `SIGCHLD` ignored that
  shell keeps a whole core busy until the next reboot once its command has finished. The agent
  stops an orphaned, childless `sh -c` that holds a core for 30 s (the page counts them).
- **The page stays reachable**: when a custom `ui_port` cannot be used, the page falls back to
  the default port 8090.
- **Commands an app got no answer to**: librespot logs `Wasn't able to reply to dealer request`
  when the connection a command from an app came through (a transfer, play, pause) closed
  while it handled the command. The agent makes the first of a run an event (then at most one
  every 10 minutes), and the page's check counts them. Picking the device in Spotify's iOS app
  can send a zeroconf login (addUser) of the signed-in account at the same moment as the transfer.
  librespot used to sign in anew on every such login, which closed the session handling the
  transfer: the app retried both every 6 s and never connected. The local patch
  `zeroconf-same-account` keeps the session for such a login. A second one within a minute still
  signs in anew, so a stuck session can be renewed from an app.
- **Fail-fast routes expire** a day after their address was last resolved, and go away when the
  settings no longer ask for them.
- **Audio CDNs picked by measurement** (`cdn_choice = "auto"`, `cdn.rs`): Spotify gives both
  clients a list of addresses for every track, one per CDN, and they try them in order, each for
  up to 10 s. Every 30 minutes the agent connects three times to each address of each CDN
  (Akamai, Cloudflare, Fastly, Google: the host names Spotify uses for them), all at once, and
  skips with fail-fast routes a CDN that answers fewer than 9 of 10 connections, or whose median
  connection takes over three times as long as the best one's and 50 ms more. The best is never
  skipped; with no CDN answering well (the network, not the CDNs) nothing changes. A change
  waits for a second round that agrees, two minutes later. Skipped CDNs are measured only while
  the PCM is closed, because their routes go for those seconds; librespot giving up on a CDN
  ("trying next" without a fail-fast route behind it) starts a round at once. The page shows
  the last round in the *Network* card.
- **How long the speaker was down**: the agent's log lives in `/tmp` and goes with a reboot, so
  every 5 minutes the agent notes in `settings/alive` that it runs (from a thread of its own, once
  the clock is set). Started again after a reboot, it adds an event saying how long the speaker
  was down, to within those 5 minutes: about a minute is a restart, longer a power cut.
- **The amplifier board's messages**: the board that drives the speaker's drivers has a
  controller of its own on a serial line to the Libre module, and the firmware logs every
  message on that line (tag `luciUART`). The board has been seen to switch to its RCA input on
  its own (a solid purple light): librespot played on, but nothing was heard until the speaker
  restarted. So that the restart does not take along what the board said, the agent keeps those
  messages in `settings/board.log` (64 KB, then one older file), from a thread of its own. Each
  is written once: not again when an agent started again finds it in logcat, and not when the
  firmware repeats it within 2 s (it sends a new volume two or three times). A secret the
  firmware hands the board (an AirPlay password) is not kept. The page shows the file under
  *Logs*.

## Audio format

The LS9's WM8904 converter takes `S16`, `S24` and `S32` natively at 44.1 kHz, Spotify's rate, so
nothing is resampled. Its driver caps the audio buffer at 64 KB: that is 371 ms at 16 bits, but
only 185 ms at 24 or 32 bits. With the speaker's own volume control (`mixer = "alsa"`) librespot
sends full-scale samples, and 16 bits with dither lose nothing audible on this 96 dB converter.
So the default is `S16`, for the longer buffer. With `mixer = "softvol"` librespot turns the
volume down itself, which at 16 bits costs resolution (one bit per 6 dB), so `S32` suits it better.

librespot always sends two channels. The speaker's amplifier board has a Stereo/Mono switch: on
stereo the speaker plays the left channel and its output for a second, passive speaker the right
one, so a single speaker misses half of a stereo mix. Neither librespot nor the firmware can mix
them down (the firmware's channel choice, left, right or stereo, is for its own stereo pairs and
its own sources). `channels = "mono"` does it in ALSA: the bundle's `alsa.conf` ends with
Lithify's definitions (`build/alsa-lithify.conf`), among them `lithify_mono`, a `route` device
that sends half of each channel to both outputs, and librespot then plays to
`lithify_mono:"<device>"`. A sound in one channel only comes out 6 dB quieter; a stereo mix keeps
its loudness.

## Build reproducibility

`versions.toml` pins librespot, Lithify's own changes to it (patch files in `build/patches/`),
alsa-lib, the Rust release and the cross-compiler image. librespot is followed on its development
branch: its releases come about once a year, its fixes every few weeks. The pin is one commit of
that branch, the one this Lithify was built and tested with; `lithify build --latest` ("update
everything" without releases) moves on to the branch's newest commit, and a patch librespot has
taken in by then is skipped by itself. (A release tag in `ref`, without `commit`, works too.) The
build log, the resolved `Cargo.lock`, the librespot commit and the key crate versions recorded in
`VERSIONS` describe exactly what was built.
