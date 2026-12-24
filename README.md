# bc250-setup

Menu-driven installer that turns a CachyOS BC-250 into a console-like box
usable entirely from game mode. Every component installs and reverts
independently.

```sh
sudo sh bc250-setup.sh
```

```
  ======== BC-250 setup ========
  1) HDMI-CEC TV control     [not installed]
  2) LED strip daemon        [not installed]
  3) Disable sleep / suspend [not installed]
  4) Guide button -> input   [not installed]
  5) Decky plugins           [not installed]
  6) Apps                    [not installed]
  7) AUR packages            [not installed]
  8) Quick, quiet boot menu  [not installed]
  9) Steam Link at 1080p     [not installed]
  c) Claude Code auto-update [not installed]

  a) Install all
  s) Status — what is actually installed
  t) Test HDMI-CEC
  u) Update this script
  r) Revert / remove
  q) Quit
```

Take a snapper snapshot before the first run. Install components one at a
time rather than `a` until you know each works on that box.

### Bazzite and other Fedora Atomic systems

The script also runs on image-based Fedora systems such as Bazzite. It
detects them by `/run/ostree-booted` and then:

- installs missing packages by layering them onto the image with
  `rpm-ostree install` (Fedora package names; applied live when possible,
  otherwise the option asks for a reboot and to be run again);
- installs Discord for Discord Deck from Flathub;
- hides option 7 (AUR packages) and option 8 (Limine boot menu), which only
  exist on CachyOS/Arch.

Everything else writes to `/etc`, `/var` and `/usr/local`, which stay
writable on these systems. Install Decky Loader first with Bazzite's
`ujust setup-decky` or let option 5 run the official installer.
`bc250-setup.sh --os` prints the detected system and the options it hides.

## Components

### 1. HDMI-CEC TV control

The TV sleeps when the board powers off. Waking it and switching the input
are manual — `cec-tv on`, `cec-tv off`, `cec-tv cycle` — or bound to the
controller's guide button with component 4.

At boot, `cec-boot-claim.service` runs `cec-tv boot-claim` once: when the TV
is on (showing another input or its own apps) it sends Image View On and
Active Source, so the TV switches to this box. It waits up to 60 s for the
address and otherwise skips quietly. It does not register on its own, so it
never fights `bc250-cec` or `cec.service` for the logical address.

If a unit on the box calls `cec-tv` with a command this script does not
have (a hand-made CEC setup), installing or refreshing CEC leaves `cec-tv`
and the CEC units untouched instead of overwriting them.

It cannot wake a TV that was off at boot. That needs the display to answer EDID
while it is in standby, and not every set does: the adapter is powered from
the DisplayPort connector, so a full poweroff wipes the EDID it was holding,
and on the next boot a silent display leaves the CEC physical address at
`f.f.f.f`. No logical address can be claimed and nothing can be transmitted,
so there is no wake command to send. It works on sets that stay reachable in
standby and cannot work on those that do not, which is not something software
can decide.

Two variants, chosen automatically:

- **With `bc250-cec` present** (it ships with the BC-250 kernel packages):
  only the poweroff standby is installed. `bc250-cec` already registers the
  adapter and answers the TV, and a second follower would fight it for
  `/dev/cec0`, making the logical address flap.
- **Without it:** `cec.service` runs `cec-follower` so the TV's queries get
  answered, plus the same standby unit.

`cec-tv off` pauses `bc250-cec` first and resumes it afterwards, because its
replug re-announces the physical address and a Samsung reads a source
appearing as "wake up" — undoing the standby a second later.

Standby at poweroff is its own unit, started as `poweroff.target` is reached
rather than hung off an `ExecStop`. By that point every normal service is
stopped, `bc250-cec` included, so nothing is left to replug the link; and
because it is wanted only by `poweroff.target`/`halt.target`, a reboot never
triggers it.

Needs a DP-to-HDMI adapter that tunnels CEC. Most cheap active ones do not.
Confirmed working: UGREEN 8K DP 1.4 to HDMI 2.1, and Chrontel CH7218 based
units. Check with `cec-ctl --list-devices` before bothering.

### 2. LED strip daemon

Clones [peterdk31/bc250_ws2812b_controller](https://github.com/peterdk31/bc250_ws2812b_controller)
to `/opt/bc250` and runs its `make install`. Optionally runs `make flash`,
which downloads the prebuilt ESP32 image from the repo's releases and writes
it with esptool — no ESP-IDF toolchain needed, but it does need internet at
flash time, and it rewrites the power/fan/BLE config partitions.

The receiver's serial port is found automatically: `/dev/led-controller`
(the udev link `make install` adds), else the first `/dev/ttyACM*` or
`/dev/ttyUSB*`. If none is plugged in, flashing is skipped with a warning.

`make install` never overwrites an existing `/etc/led-controller/config.json`.
The installer then sets `strip.leds` to 26, the length of the BC-250 front
strip, on a fresh or existing config. `strip.pin` and `serial.port` keep their
defaults (4 and `/dev/led-controller`); change them by hand only if your
wiring differs, then `systemctl restart led-controller`.

### 3. Disable sleep / suspend

Masks `sleep.target`, `suspend.target`, `hibernate.target` and
`hybrid-sleep.target` — these boards hang on resume, so nothing should be
able to suspend them, including a CEC standby arriving over the bus. Adds a
logind drop-in setting `HandlePowerKey=poweroff`, which takes effect at the next
boot. It deliberately does not restart `systemd-logind`: that would drop the
running game-mode session and leave the screen black.

### 4. Guide button → input

Pressing the controller's guide button (Xbox, PS or Steam button) wakes the TV and claims the input.
An evdev listener watches for `BTN_MODE` with a 3-second debounce (guide is
also Steam's menu button). It opens each input device at most once and then
holds it, caching which paths are not gamepads, so at steady state it opens
nothing: repeatedly reopening the keyboard and pad to re-read their
capabilities left the controller dead in game mode until a key was pressed. Optionally adds a udev rule that does the same on
controller connect, as a fallback if Steam grabs the pad exclusively.

Check Steam isn't eating the button first: `sudo evtest`, press guide, look
for `BTN_MODE`.

### 5. Decky plugins

Opens a list of every plugin below with its status: not installed, up to
date, or an update with both version numbers. Pick one to install or update
it, pick an up-to-date one to remove it, or press `a` to install and update
everything that needs it. Decky Loader is offered first if it's missing, and
Decky restarts once when you leave the list if anything changed.

Four plugins are embedded in the script as base64 — no separate files
needed:

| Plugin | What it does |
|---|---|
| BC-250 Lighting | WS2812B strip and Nollie fan zones; turns both off after a set time with no controller input and nothing playing |
| System Updates | System updates and notifications from game mode (CachyOS or Bazzite, detected by itself) |
| Discord Deck | Voice channels, friends and direct calls, audio device switching, speaking indicators |
| CEC Remote | TV/soundbar volume and mute, TV power, switch the TV to this box |

One more plugin that isn't in the Decky store is downloaded from its own
GitHub releases at install time, so you always get the newest one:

| Plugin | What it does |
|---|---|
| [Quick Tab](https://github.com/moi952/decky-quick-tab) | Pins any Decky plugin as its own tab in the Quick Access Menu; updates itself from its Settings page |

Two store plugins are offered too, so a fresh box gets everything in one go:
**ProtonDB Badges** and **CSS Loader**. They're downloaded from the Decky
store, checked against the store's sha256 and set up with the same ownership
the store uses, so Decky shows their updates as usual afterwards.

The menu checks what's already installed and only asks about a plugin that is
missing (`install`) or older than the one on offer (`update v0.2.0 -> v0.2.1`).
Up-to-date ones are listed and skipped.

Installs Decky Loader first if it's missing, using the official installer.
The copies under `plugins/` are the same zips, kept as a backup and for
installing by hand.

Decky only offers updates for plugins in its own store, so these never get its
update badge. System Updates fills that in: each time it checks (and on "Check
again") it reads `plugins/versions.json` from this repo, compares it with the
installed copies, notifies when one is newer and shows an Update button that
replaces them. Decky isn't restarted on its own: a "Restart Decky now" button
appears instead, and both buttons stay disabled while a system update is
running. A system update also refuses to start when the box was booted from a
Limine snapshot entry (changes would only live in a small RAM overlay) or when
the system drive has less than 3 GB free. When changing a plugin, bump `version` in its
`package.json` and the matching entry in `plugins/versions.json`, then rebuild
the zip and re-embed it.

It does the same for this script: every run records where the script lives in
`/var/lib/bc250-setup/script-path`, and System Updates compares that file with
the repo copy and offers an "Update setup tool" button (keeps a `.bak`, then
flags the next run to re-apply installed components, as `u` does). A copy
inside a git checkout is left to `git pull`.

System Updates' Tools tab also runs this script's menu options without a
terminal: each option (except Decky plugins and Experiments) can be installed
or removed there, plus Install all, Status check and Test HDMI-CEC. It calls
`--install <option>`, `--remove <option>`, `--install-all`, `--status` and
`--test-cec`, where every question takes its default answer (removing keeps
data, the ESP32 is only flashed when a new firmware release is out).
Its Decky plugins group installs or removes the same plugins as option 5
(`--plugins`, `--plugin-install <id>`, `--plugin-remove <id>`), without
restarting Decky; Discord Deck's credentials are then entered through its own
phone setup page.

No credentials are baked in. Discord Deck stores its client ID and secret in
Decky's settings dir at runtime (mode 600), not in the plugin.

Installing Discord Deck offers to set those credentials up front, writing
`~/homebrew/settings/discord-deck/config.json` directly so you don't have to
type two long strings into a text field with a controller. It prints the
steps and skips if a config already exists:

1. <https://discord.com/developers/applications>
2. New Application, any name
3. OAuth2 in the sidebar
4. Under Redirects, add `http://localhost`, then Save Changes
5. Copy the Client ID
6. Reset Secret, copy that

Discord has no anonymous path for this — the client ID identifies the app to
the local RPC socket and the secret is required to exchange the auth code for
a token, so every install needs its own application.

### 6. Apps

A list of apps that are added to the Steam library automatically (System
Updates adds the shortcut within a few seconds in game mode, and takes it out
again when the app is removed here):

| App | How |
|---|---|
| Android TV | Waydroid, below |
| Xbox Cloud Gaming | Microsoft Edge (Flatpak) full screen on xbox.com/play, launched by `~/xbox-cloud-gaming.sh`. Add [Better xCloud](https://better-xcloud.github.io/chromium/) once in desktop mode (Tampermonkey plus its userscript) for controller-friendly menus |
| GeForce NOW | Microsoft Edge (Flatpak) full screen on play.geforcenow.com, launched by `~/geforce-now.sh`. NVIDIA's own Linux app can't run on the BC-250 (it needs a Vulkan video-decode queue the GPU lacks), so video is decoded on the CPU |
| Discord | Whichever Discord client is installed (Arch's `discord` if none), launched by `~/discord.sh` |
| JDownloader 2 | JDownloader 2 (Flatpak), launched by `~/jdownloader.sh`. Its shortcut gets a mouse-style controller layout: right stick moves the pointer, right trigger or A/Cross clicks, left trigger right-clicks, left stick scrolls, B/Circle goes back, X/Square pastes links, Y/Triangle opens the keyboard |
| Xodus Nexus | [Xodus Nexus](https://github.com/domsvoboda/xodus-nexus), an open-source launcher for PC Game Pass and Microsoft Store games. Its AppImage from the latest GitHub release (checked against its SHA-512) goes to `~/.local/opt/xodus-nexus`, launched by `~/xodus-nexus.sh`. System Updates offers each new release. On first start, install the backend and the Nexus runtime from its Settings, then sign in with a Microsoft account |

In Xbox Cloud Gaming and GeForce NOW, press View and Menu together for the Xbox button, since Steam keeps the real one for itself in game mode. A small Edge add-on that the launchers load handles this.

The cloud gaming launchers clear `LD_PRELOAD` before starting the Flatpak, so
Steam's overlay library doesn't get loaded into them.

A shortcut System Updates creates also gets library art (capsule, wide capsule,
hero, logo) and an icon: the top-rated art on SteamGridDB when a free API key is
entered on System Updates' Tools tab (SteamGridDB key), otherwise drawn from the
app's own icon. A "Fetch library art" button there redoes the art for shortcuts
you already have. Shortcuts that already exist, and art you set yourself, are
only changed by that button.

#### Android TV (Waydroid)

Installs `waydroid`, `cage` and `wlr-randr`, downloads and initialises the
WayDroid-ATV images from its OTA channel (falling back to
`*waydroid_tv*system*.zip`/`*vendor*.zip` in Downloads only if that fails),
enables the container, sets controller passthrough props, and writes
`~/waydroid-tv.sh`.

The launcher hands Android only Steam's virtual pad (`Microsoft X-Box 360
pad*`), so physical controllers stay hidden and presses don't leak through
while you're in the Steam UI. **Steam Input must be on for the shortcut** or
that virtual pad won't exist and Android will see no controller at all.

Steam keeps the guide button (Xbox / PS) for its own menu, so Android never gets a Home
press from it. **Hold View or Menu (Create or Options on PlayStation, the two small buttons) for about a second**
to go Home instead. A short tap still reaches Android as a normal press. This is a small root
service, `atv-home-button`, that reads the same virtual pad and presses Home
with `waydroid shell input keyevent 3`, only while the Android TV window is up.
It needs no sudo rule.

Still manual: adding `~/waydroid-tv.sh` to Steam as a non-Steam game.

### 7. AUR packages

Everything this script builds from the AUR sits in this submenu, so it is
easy to see what comes from there rather than from the CachyOS repos. Pick
an installed one to remove it. AUR packages are optional: **Install all**
skips them, so they go on only when picked here.

| Package | What it is | Installed by |
| --- | --- | --- |
| `bc250-control-center-git` | BC-250 Control Center (below) | this menu |
| `cyan-skillfish-governor-smu` | GPU governor | Control Center's **Prepare dependencies** |
| `umr` / `umr-git` | AMD GPU debugger, only when the repos can't provide it | Control Center's **Prepare dependencies** |

The submenu shows which of the last two are installed, and `l` lists every
package on the box that no configured repo provides (`pacman -Qm`).

**BC-250 Control Center** installs
[movacx/bc250-control-center](https://github.com/movacx/bc250-control-center)
from the AUR (`bc250-control-center-git`) — system monitoring, GPU control,
CPU tuning, compute units and fan control in one desktop app.

Needs an AUR helper; offers to install `paru` if none is found. The build
runs as the invoking user, since AUR helpers refuse to run as root, so it
asks for a password partway through.

After installing, launch it and choose **Prepare dependencies** on its
dashboard — it detects the distro and pulls the governor, fan and CU tools
itself. Revert removes the package but leaves those dependencies alone.

### 9. Steam Link at 1080p

Steam Link and Remote Play ask the box for a 1080p stream, and gamescope
captures a 4K output by cropping it to that size rather than scaling it, so
the client only sees the top-left quarter of the screen. This installs a
user service, `bc250-stream-res`, that follows
`~/.steam/steam/logs/streaming_log.txt`: when a stream starts it puts the TV
output on 1920x1080, and about 15 seconds after the stream ends it restores
the previous mode.

It switches modes the same way Steam's Display → Resolution setting does,
with a line for the display in `~/.config/gamescope/modes.cfg` followed by a
`GAMESCOPE_DISPLAY_MODE_NUDGE`. On restore it removes only the line it added
and puts back any line it replaced; if the resolution was changed in Steam
during the stream, it leaves the file alone. A stream cut off by a reboot is
restored when the service next starts. Set `BC250_STREAM_MODE` in the unit
to use a different mode.

### c. Claude Code auto-update

Claude Code only updates itself when it is the native install in
`~/.local/bin`. A copy from pacman/the AUR or from npm stays on the version it
was installed at, which can leave features such as Remote Control out of
reach. This option runs the official native installer as your user, then
removes any pacman or npm copy so the native one is the `claude` on `PATH`
(`/etc/fish/conf.d/bc250-local-bin.fish` adds `~/.local/bin` for fish).

A user timer, `bc250-claude-update.timer`, runs `claude update` five minutes
after login and every 6 hours after that, so it is current even when Claude
Code has not been opened for a while. A Claude Code process that is already
running keeps its version until it is restarted. Revert removes the timer and
leaves Claude Code installed. Not part of **Install all**.

## Status

The `[installed]` tags in the menu only read the marker files under
`/var/lib/bc250-setup`. `s` checks the system itself — binaries, unit states,
masked targets, config values, installed packages — and marks each line:

```
  1. HDMI-CEC TV control            [installed]
     [+] /dev/cec0            addr 2.0.0.0, mask 0x0010
     [+] TV                   reports on
     [!] cec-tv               missing: /usr/local/bin/cec-tv
     [+] cec.service          enabled, active
     [!] cec-standby          unit missing
     [+] bc250-cec            running (owns registration)
```

`[+]` fine, `[-]` not installed, `[!]` marked installed but broken. The count
of `[!]` lines is summarised at the end. This is what catches a component
that was installed once and has since lost a file or a unit — a system
update, a half-finished revert, a manual edit.

## Updating

`u` fetches the newest copy of the script from this repo and replaces the
running one, so a box only ever needs the single file. It tries, in order:

1. `git pull` — if the script sits in a git checkout. Runs as whoever owns
   the checkout, so git doesn't refuse on ownership and no root-owned objects
   are left behind.
2. `gh` — works while the repo is private, if the CLI is signed in
   (`pacman -S github-cli && gh auth login`).
3. A plain `raw.githubusercontent.com` download — works once the repo is
   public.

The download is checked before it goes anywhere near the real path: it must
parse as shell and contain this installer's own menu text, so a 404 page or
a truncated transfer can't clobber a working copy. An identical file is
reported as already current and nothing is written. Otherwise the old
version is kept as `bc250-setup.sh.bak` and the new one moved into place with
`mv`, which is a rename — the copy the running shell is still reading stays
intact. It then offers to re-exec on the new version.

Updating the script does not touch the helper scripts and units an install
already wrote to disk, so a newer version can sit there while the old files
keep running. After an update the next start offers to re-apply the
components that are marked installed. For Android TV that re-writes only the
launcher, the hold-View/Menu service and the sudoers rule, not Waydroid itself. The
LED daemon, Decky and Control Center install external software rather than
files this script owns, so an update never stales those.

## Notes

- Run with `sudo`, not from a root shell. It reads `SUDO_USER` to find the
  real user, so it works unchanged whatever the account is called.
- State lives in `/var/lib/bc250-setup`, so revert only undoes what the
  script actually did.
- `systemctl stop cec.service` also turns the TV off, since `ExecStop` fires
  on any stop and not just shutdown.
