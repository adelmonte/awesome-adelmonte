# awesome-adelmonte

Software I've built for Linux and Android.

## Contents

- [Blood](#blood)
- [native](#native)
- [Android](#android)
- [Desktop apps](#desktop-apps)
- [Desktop components](#desktop-components)
- [Games](#games)
- [System](#system)
- [Terminal](#terminal)
- [Other](#other)
- [Older](#older)

## Blood

Programs in [Blood](https://github.com/anomalyco/blood). Where a program also has a Rust version, this is the one that gets the work now.

### [compositor](https://github.com/adelmonte/compositor)

A scrolling Wayland compositor drawn with Vulkan. It looks and moves like
[niri](https://github.com/YaLTeR/niri) and reads niri's `config.kdl` as it is.

- High dynamic range and color management
- Only the parts of the screen that changed are drawn again
- Screen sharing through PipeWire; no X11

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/compositor-dark.svg"><img src="badges/compositor-light.svg" height="20" alt="language, stars and forks"></picture>

Build from the repo with `blood`

### [terminal-blood](https://github.com/adelmonte/terminal-blood)

A Wayland terminal: a port of [terminal](https://github.com/adelmonte/terminal), with the same
config file, options, shortcuts and `terminal @` remote control.

- Speaks the protocols kitty introduced, so programs written for kitty work unchanged
- Same `~/.config/terminal/config.toml` as the Rust version
- Wayland only

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/terminal-blood-dark.svg"><img src="badges/terminal-blood-light.svg" height="20" alt="language, stars and forks"></picture>

Build from the repo with `blood`

### [nattop-blood](https://github.com/adelmonte/nattop-blood)

[nattop](#nattop), the process and system monitor, rewritten in Blood.

- Same tabs, keys, mouse and options
- Same config file, `~/.config/nattop/config.toml`
- Draws the same screens

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/nattop-blood-dark.svg"><img src="badges/nattop-blood-light.svg" height="20" alt="language, stars and forks"></picture>

Build from the repo with `blood`

### [dns-daemon](https://github.com/adelmonte/dns-daemon)

A small caching DNS server that asks over HTTPS.

- Renews answers before they run out, and asks a backup server when the first is slow
- Never logs names and never falls back to unencrypted DNS
- About 11 MB of memory; doesn't run as root

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/dns-daemon-dark.svg"><img src="badges/dns-daemon-light.svg" height="20" alt="language, stars and forks"></picture>

Build from the repo with `blood`

### [bloodcryptfs](https://github.com/adelmonte/bloodcryptfs)

[gocryptfs](https://github.com/rfjakob/gocryptfs) rewritten in Blood: an encrypted filesystem
that keeps your files encrypted in an ordinary directory. New, and nobody has audited it.

- gocryptfs's format on disk: either program opens what the other made
- gocryptfs's options
- Tested against the real gocryptfs

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/bloodcryptfs-dark.svg"><img src="badges/bloodcryptfs-light.svg" height="20" alt="language, stars and forks"></picture>

Build from the repo with `blood`

## native

The [native](https://nativelinux.io) Linux distribution: every package compiled for your processor by your own build server.

### [native](https://github.com/adelmonte/native)

The package manager. It installs and updates signed packages from your buildbot.

- Undo, holds and downgrades
- Config files merged on upgrade, with your changes kept
- Packages from several trees, each opted into

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/native-dark.svg"><img src="badges/native-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

### [buildbot](https://github.com/adelmonte/buildbot)

The build server. It builds your build files from source for your CPU, checks upstream
every hour for new releases and serves the results as a signed repo for native.

- Only the packages you choose, each built for your exact processor
- One repo per machine when they have different CPUs
- `buildbot new` writes a build file from a project's URL

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/buildbot-dark.svg"><img src="badges/buildbot-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

### [native-tree](https://github.com/adelmonte/native-tree)

The build files: a popular selection of applications, for your own buildbot.

- Tiers: a text-mode base, the desktop and a catalogue
- A `release-check.toml` per package says where new releases are announced
- 0BSD packaging; each program keeps its own license

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/native-tree-dark.svg"><img src="badges/native-tree-light.svg" height="20" alt="language, stars and forks"></picture>

Set it as `tree_upstream` in `/etc/buildbot.toml`, then `buildbot add <name>`

### [native-install](https://github.com/adelmonte/native-install)

The installer on native's ISOs, and the helpers an install and a repair need.

- A menu, or an `install.toml` for installs that ask nothing
- `--dry-run` prints every step and runs none
- `native-chroot` and `native-boot` for repairs and boot entries

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/native-install-dark.svg"><img src="badges/native-install-light.svg" height="20" alt="language, stars and forks"></picture>

Comes on the ISOs

### [native-iso](https://github.com/adelmonte/native-iso)

Builds native's ISOs from a package repo: a live desktop and a text-only one.

- A separate buildbot builds the ISO's packages once, for plain x86-64
- Editions list what each live system has installed
- The installed system converts to builds for its own CPU

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/native-iso-dark.svg"><img src="badges/native-iso-light.svg" height="20" alt="language, stars and forks"></picture>

Build from the repo

### [native-desktop](https://github.com/adelmonte/native-desktop)

native's default desktop: compositor, panel, launcher, terminal and the programs around them,
with the settings they start with.

- Six packages from one build file
- Every part replaceable by another desktop or compositor in the tree
- Wayland only

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/native-desktop-dark.svg"><img src="badges/native-desktop-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

### [kernel-tailor](https://github.com/adelmonte/kernel-tailor)

Makes a kernel for one machine: it records what the machine uses, trims a full configuration
down to that and checks that nothing needed was lost.

- Repeat the scan after plugging in a dock, phone or printer
- Fails with names when anything is missing
- Writes a build file that buildbot rebuilds for every kernel.org release

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/kernel-tailor-dark.svg"><img src="badges/kernel-tailor-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

## Android

### [lanlink-android](https://github.com/adelmonte/lanlink-android)

The phone side of [lanlink](https://github.com/adelmonte/lanlink), a small KDE Connect
alternative. Plain Kotlin on the Android SDK, with no AndroidX or Compose.

- Send files, text and links to a computer, from the app or the share sheet
- Media controls for whatever plays on the computer, and a touchpad and keyboard for it
- Lets the computer browse the phone's storage

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/lanlink-android-dark.svg"><img src="badges/lanlink-android-light.svg" height="20" alt="language, stars and forks"></picture>

Install the APK from the [Releases](https://github.com/adelmonte/lanlink-android/releases) page

### [music-android](https://github.com/adelmonte/music-android)

The Android companion to [music-tui](https://github.com/adelmonte/music-tui): your music,
Spotify playlists, internet radio and podcasts in one app, built with Material 3 Expressive.

- Search, charts, recommendations and song radios; anything you play is saved as a tagged file
- About 50,000 radio stations and a podcast player that remembers where you stopped
- Spotify playlists imported from Exportify or linked to stay in step

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/music-android-dark.svg"><img src="badges/music-android-light.svg" height="20" alt="language, stars and forks"></picture>

Install the APK from the [Releases](https://github.com/adelmonte/music-android/releases) page

### [victoria-launcher](https://github.com/adelmonte/victoria-launcher)

A minimal, list-based Android home screen and an open source alternative to Niagara Launcher.

<img src="screenshots/victoria-launcher.png" width="720" alt="victoria-launcher">

- Swipe in from either edge for the A-Z list, and slide along the letters to jump
- Rename apps, change icons, hide them or file them in folders
- Every gap, height and margin adjustable, with search over all the settings

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/victoria-launcher-dark.svg"><img src="badges/victoria-launcher-light.svg" height="20" alt="language, stars and forks"></picture>

Install from [F-Droid](https://f-droid.org/packages/dev.victorialauncher/) or the APK on the [Releases](https://github.com/adelmonte/victoria-launcher/releases) page

## Desktop apps

### [document-viewer](https://github.com/adelmonte/document-viewer)

A document viewer for PDF, DjVu, DVI, TIFF, images and comic books, in pure Rust.

<img src="screenshots/document-viewer.png" width="720" alt="document-viewer">

- No GTK, Qt, glib, cairo or poppler
- PDFs rendered with hayro, DjVu with djvu-rs
- egui interface

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/document-viewer-dark.svg"><img src="badges/document-viewer-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the PKGBUILD in the repo

### [firefox-dark](https://github.com/adelmonte/firefox-dark)

Dark mode for every website, built into Firefox's style engine: Firefox converts the colors
while it computes a page's styles, so pages are dark from the first paint.

- About a third of Dark Reader's main-thread time and half its memory
- A patch for Firefox and an add-on for the settings
- Imports settings exported from Dark Reader

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/firefox-dark-dark.svg"><img src="badges/firefox-dark-light.svg" height="20" alt="language, stars and forks"></picture>

Build Firefox with the patch in the repo

### [flash-cards](https://github.com/adelmonte/flash-cards)

A flashcard app that studies your existing Anki collection. Built with egui.

<img src="screenshots/flash-cards.png" width="720" alt="flash-cards">

- FSRS scheduling, with new cards paced to fit a daily time budget
- Typed answers, card audio, and recording yourself to compare
- Drills for German articles and plurals

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/flash-cards-dark.svg"><img src="badges/flash-cards-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the repo

### [image-view](https://github.com/adelmonte/image-view)

A minimal, keyboard-driven image viewer: an egui port of qView. No GTK, no Qt.

<img src="screenshots/image-view.png" width="720" alt="image-view">

- qView's behavior, settings and shortcuts
- Color management with lcms2
- Wayland

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/image-view-dark.svg"><img src="badges/image-view-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the AUR: [`image-view`](https://aur.archlinux.org/packages/image-view)

### [langis-gui](https://github.com/adelmonte/langis-gui)

Signal Desktop, 1:1, in native Rust. No Electron. Built with egui on
[langis](https://github.com/adelmonte/langis), a Signal client library. Unofficial.

<img src="screenshots/langis-gui.png" width="720" alt="langis-gui">

- Same layout, colors, fonts, icons and menus as Signal Desktop
- Links to your phone as a secondary device
- Chats, groups, calls, stories, reactions, polls, voice messages and stickers

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/langis-gui-dark.svg"><img src="badges/langis-gui-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the AUR: [`langis-gui`](https://aur.archlinux.org/packages/langis-gui)

### [terminal](https://github.com/adelmonte/terminal)

A GPU-accelerated Wayland terminal in Rust that speaks the protocols kitty introduced, so
programs written for kitty work unchanged. [terminal-blood](#terminal-blood) is the version that gets the work now.

- Keyboard, graphics and text sizing protocols from kitty
- xterm-compatible emulation, truecolor, synchronized output
- Wayland only

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/terminal-dark.svg"><img src="badges/terminal-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

## Desktop components

### [emoji-picker-rs](https://github.com/adelmonte/emoji-picker-rs)

A Wayland emoji picker built on [gui-toolkit](https://github.com/adelmonte/gui-toolkit), no GTK.

<img src="screenshots/emoji-picker-rs.png" width="720" alt="emoji-picker-rs">

- Search by typing, click to insert
- Types the emoji with wtype, or copies it with wl-copy
- First frame in about 50 ms from a keybind

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/emoji-picker-rs-dark.svg"><img src="badges/emoji-picker-rs-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the PKGBUILD in the repo

### [idle-daemon](https://github.com/adelmonte/idle-daemon)

An idle manager for Wayland compositors with `ext-idle-notify-v1`, replacing swayidle.

- Any number of timeouts, each with an idle and a resume command
- Respects idle inhibitors and logind inhibitor locks
- A before-sleep command that suspend waits for

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/idle-daemon-dark.svg"><img src="badges/idle-daemon-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

### [launcher](https://github.com/adelmonte/launcher)

An application launcher for Waybar, replacing Xfce's Whisker Menu.

<img src="screenshots/launcher.png" width="720" alt="launcher">

- Starred favorites, reordered by dragging
- Categories, search and full keyboard navigation
- Runs anything that isn't an app as a command; daemon mode toggles instantly

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/launcher-dark.svg"><img src="badges/launcher-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the PKGBUILD in the repo

### [niri_window_buttons](https://github.com/adelmonte/niri_window_buttons)

A Waybar module with traditional window buttons for niri.

<img src="screenshots/niri-window-buttons.png" width="720" alt="niri_window_buttons">

- App icons and titles, with configurable click actions and a context menu
- Per-app rules, window filtering and multi-select
- Drag and drop reordering, multi-monitor support

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/niri_window_buttons-dark.svg"><img src="badges/niri_window_buttons-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the AUR: [`niri_window_buttons`](https://aur.archlinux.org/packages/niri_window_buttons)

### [niri_workspaces](https://github.com/adelmonte/niri_workspaces)

A Waybar module for niri workspaces, with pie chart icons showing how many windows each one has.

<img src="screenshots/niri-workspaces.png" width="384" alt="niri_workspaces">

- Custom format strings and icons by workspace state and name
- Click to switch, drag and drop to reorder
- Multi-monitor support and CSS styling by state

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/niri_workspaces-dark.svg"><img src="badges/niri_workspaces-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the repo

### [panel](https://github.com/adelmonte/panel)

A status bar for Wayland, configured like waybar with a JSONC config and CSS, with no GTK or Qt.

- Battery, weather, now playing, notifications, clock, network, Bluetooth and audio built in, with no helper scripts
- Renders at the output's fractional scale
- Workspace and taskbar modules for niri

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/panel-dark.svg"><img src="badges/panel-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

### [notification-daemon](https://github.com/adelmonte/notification-daemon)

A notification daemon and notification center for Wayland, and a lighter replacement for
SwayNotificationCenter. No GTK and no GPU context.

<img src="screenshots/notification-daemon.png" width="720" alt="notification-daemon">

- Popups with icons, images, progress bars and action buttons; a center with history and Do Not Disturb
- A one-click Copy button on verification codes
- Rules, hooks, sounds and a Waybar module

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/notification-daemon-dark.svg"><img src="badges/notification-daemon-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the PKGBUILD in the repo

### [screenlock](https://github.com/adelmonte/screenlock)

A minimal Wayland screen locker: `ext-session-lock-v1`, PAM, and its own drawing with no GUI toolkit.

- Clock and date, with optional sub-second clocks
- Fractional scaling, multiple monitors and hotplug
- Lock and unlock command hooks

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/screenlock-dark.svg"><img src="badges/screenlock-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

### [simplecal](https://github.com/adelmonte/simplecal)

A small popup calendar for Wayland bars, replacing gsimplecal without GTK.

<img src="screenshots/simplecal.png" width="290" alt="simplecal">

- Month grid with month and year pickers, wheel and keyboard navigation
- Running it again closes it, so one bar button toggles it
- Every font, size and color themeable from a TOML file

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/simplecal-dark.svg"><img src="badges/simplecal-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the PKGBUILD in the repo

### [text_expander](https://github.com/adelmonte/text_expander)

A text expander for Wayland and a lighter replacement for espanso. It reads espanso config files.

```yaml
# ~/.config/text_expander/match/base.yml
matches:
  - trigger: ":date"
    replace: "{{date}}"
    vars:
      - name: date
        type: date
        params:
          format: "%Y-%m-%d"
```

- Simple triggers, variables and shell commands
- Works with keyd and kmonad setups
- No root needed, only the input group

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/text_expander-dark.svg"><img src="badges/text_expander-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the AUR: [`text_expander`](https://aur.archlinux.org/packages/text_expander)

### [wallpaper-daemon](https://github.com/adelmonte/wallpaper-daemon)

An animated wallpaper daemon for Wayland: a renamed and maintained fork of
[awww](https://codeberg.org/LGFae/awww) (formerly swww), with its protocol, features and command line.

- Animated images and transitions
- Controlled at runtime with `wallpaper`
- Only the names differ from awww

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/wallpaper-daemon-dark.svg"><img src="badges/wallpaper-daemon-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

### [xdg-desktop-portal-plain](https://github.com/adelmonte/xdg-desktop-portal-plain)

An xdg-desktop-portal backend for niri without GTK: everything xdg-desktop-portal-gtk does,
plus screen sharing.

- Settings (dark mode, accent color, themes and fonts for sandboxed apps), AppChooser, notifications and inhibit
- Screen sharing through niri
- File dialogs come from a separate backend such as [xdg-desktop-portal-tui](https://github.com/adelmonte/xdg-desktop-portal-tui)

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/xdg-desktop-portal-plain-dark.svg"><img src="badges/xdg-desktop-portal-plain-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the PKGBUILD in the repo

## Games

### [hearts-rs](https://github.com/adelmonte/hearts-rs)

Windows 95 style Hearts as one static native Wayland binary, with no shared libraries. A rewrite of qt-hearts.

<img src="screenshots/hearts-rs.png" width="720" alt="hearts-rs">

- Three computer players at Easy, Medium or Hard, ported from qt-hearts
- Passing, shooting the moon and the usual rules
- About 3.4 MB, no X11 or XWayland

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/hearts-rs-dark.svg"><img src="badges/hearts-rs-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the AUR: [`hearts-rs`](https://aur.archlinux.org/packages/hearts-rs)

### [qt-hearts](https://github.com/adelmonte/qt-hearts)

Classic Hearts built with Qt6.

<img src="screenshots/qt-hearts.png" width="720" alt="qt-hearts">

- Three computer players at three difficulty levels
- Undo, sound effects and statistics
- KDE card decks

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/qt-hearts-dark.svg"><img src="badges/qt-hearts-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the AUR: [`qt-hearts`](https://aur.archlinux.org/packages/qt-hearts)

### [solitaire-rs](https://github.com/adelmonte/solitaire-rs)

Windows 95 style Klondike solitaire as one static native Wayland binary, with no shared libraries.

<img src="screenshots/solitaire-rs.png" width="720" alt="solitaire-rs">

- KPatience's rules and deal numbers
- Works with KDE card decks
- About 3.3 MB, no X11 or XWayland

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/solitaire-rs-dark.svg"><img src="badges/solitaire-rs-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the AUR: [`solitaire-rs`](https://aur.archlinux.org/packages/solitaire-rs)

## System

### [arch-native](https://github.com/adelmonte/arch-native)

Rebuilds your installed packages from source with compiler flags tuned for your CPU, signs
them and serves them as a pacman repo. A helper then swaps your installed packages for the
optimized builds.

```
$ sudo native-sync
native-sync: 853 / 1197  (71%)
native-sync: patches  41 ok, 2 review, 1 fail
```

- A build daemon for the build host, and a client for each machine using the packages
- Per-package patches and choice of what gets built
- Works on any pacman-based distro

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/arch-native-dark.svg"><img src="badges/arch-native-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the AUR: [`arch-native`](https://aur.archlinux.org/packages/arch-native), [`arch-native-client`](https://aur.archlinux.org/packages/arch-native-client)

### [Auto Adaptive Backlight](https://github.com/adelmonte/Auto_Adaptive_Backlight)

Adjusts a laptop's screen brightness from its ambient light sensor.

```sh
ls /sys/bus/iio/devices/      # iio:device0 or similar means a sensor is there
sudo systemctl enable --now auto-brightness.timer
```

- Reads the sensor through IIO
- Runs as a systemd service and timer

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/Auto_Adaptive_Backlight-dark.svg"><img src="badges/Auto_Adaptive_Backlight-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the repo

### [bus-daemon](https://github.com/adelmonte/bus-daemon)

A message bus that speaks the D-Bus wire protocol, so programs that talk to `dbus-daemon`
talk to this unchanged.

- Never starts programs itself: it asks init-sv's supervisor to start the service
- No setuid helper and no `.service` files
- Replaces the daemon only; programs keep their client libraries

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/bus-daemon-dark.svg"><img src="badges/bus-daemon-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

### [hdas](https://github.com/adelmonte/hdas)

Tracks which packages create files in your home directory, so you can clean up what a
package left behind after you uninstall it.

<img src="screenshots/hdas.png" width="720" alt="hdas">

- eBPF tracing of file operations, attributed through the process tree to a package
- pacman, portage, dpkg, rpm, xbps and apk, plus Flatpak, Snap, Nix, Guix and AppImage
- Orphan detection and safe cleanup with dry runs

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/hdas-dark.svg"><img src="badges/hdas-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the AUR: [`hdas`](https://aur.archlinux.org/packages/hdas)

### [init-sv](https://github.com/adelmonte/init-sv)

A small init system for Linux: `init` (process 1), `supervisor` (runs your services) and
`svctrl` (controls them). Does what dinit doesn't: cgroups, sd_notify and socket activation.

```
$ svctrl start web
web: exited with code 1
  last output:
    09:43:24 httpd: bind: Address already in use
```

- Every service in its own cgroup, so stopping it stops everything it started, with per-service memory limits
- sd_notify readiness and a watchdog for hung daemons, with no wrappers or sleep loops
- Starts daemons on the first connection to their socket; survives a crash of its service manager

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/init-sv-dark.svg"><img src="badges/init-sv-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the PKGBUILD in the repo

### [log-daemon](https://github.com/adelmonte/log-daemon)

A small system logger: what programs send to `/dev/log` and what the kernel says, as plain text,
one file per program.

- `kernel.log` for this boot and the one before
- Logins and sudo in their own file
- Plain text under `/var/log`

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/log-daemon-dark.svg"><img src="badges/log-daemon-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

### [mic-led-daemon](https://github.com/adelmonte/mic-led-daemon)

Keeps the keyboard's mic-mute light showing whether the default microphone is muted, which the
kernel's own trigger can't see when PipeWire or PulseAudio does the muting.

- Follows the default microphone as it changes
- Reconnects when the audio server restarts
- Finds the light by itself

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/mic-led-daemon-dark.svg"><img src="badges/mic-led-daemon-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

### [network-daemon](https://github.com/adelmonte/network-daemon)

A network manager daemon that replaces NetworkManager. It drives iwd for Wi-Fi and configures
everything else itself.

- Ethernet with a built-in DHCP client, WireGuard, OpenVPN, VLAN, bridge and bond
- Static IP, DNS, routes, MAC privacy and enterprise Wi-Fi per connection
- NetworkManager-compatible dispatcher scripts

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/network-daemon-dark.svg"><img src="badges/network-daemon-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

### [Network-Aware Firewall](https://github.com/adelmonte/Network_Aware_Firewall)

An nftables firewall that switches between home and public rules on its own, through a
NetworkManager dispatcher hook.

```
fw status          # current firewall mode and network
fw trust           # add the current network to the trusted list
fw home / public   # apply a rule set by hand
```

- Boots with the public rules; trusted networks get the home rules
- Every switch is logged to the journal
- No dependencies beyond nftables and NetworkManager

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/Network_Aware_Firewall-dark.svg"><img src="badges/Network_Aware_Firewall-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the repo

### [pkgbuild-audit](https://github.com/adelmonte/pkgbuild-audit)

A security scanner for PKGBUILDs that lists what it finds and leaves the decision to you,
with no trust score and no automatic blocking. A fork of
[Sohimaster/traur](https://github.com/Sohimaster/traur).

<img src="screenshots/pkgbuild-audit.png" width="720" alt="pkgbuild-audit">

- Checks PKGBUILDs, .install scripts, source URLs, AUR metadata and git history
- Wraps makepkg so every AUR build through yay or paru is scanned first
- Works on any PKGBUILD: AUR, ABS or your own

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/pkgbuild-audit-dark.svg"><img src="badges/pkgbuild-audit-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the PKGBUILD in the repo

### [process-priority-daemon](https://github.com/adelmonte/process-priority-daemon)

Sets process priorities (nice, I/O priority, scheduler policy, OOM score) from a TOML file. It replaces ananicy-cpp.

- Listens to the kernel's process events, so nothing polls
- A process gets its priorities the moment it starts
- Children inherit priorities unless a rule matches them

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/process-priority-daemon-dark.svg"><img src="badges/process-priority-daemon-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

### [schedule-daemon](https://github.com/adelmonte/schedule-daemon)

Runs commands on a schedule: one small file per job and a schedule you can read out loud.

- `when = "every week"`, not five-field patterns
- `schedule` shows when each job last ran, how it went and when it runs next
- System and per-user jobs

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/schedule-daemon-dark.svg"><img src="badges/schedule-daemon-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

### [session-daemon](https://github.com/adelmonte/session-daemon)

The small root program that opens the screen and input devices for a Wayland compositor, so
the compositor runs as you.

- Speaks seatd's protocol, so libseat compositors need no changes
- Opens displays and input devices, nothing else
- The compositor itself runs without root

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/session-daemon-dark.svg"><img src="badges/session-daemon-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

### [system-files](https://github.com/adelmonte/system-files)

`etmpfiles` and `esysusers`: the files, folders, users and groups a system needs, from the
`tmpfiles.d` and `sysusers.d` lists packages ship.

- Same lists and options as systemd-tmpfiles and systemd-sysusers
- No systemd or its source needed
- Run at boot and after installs

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/system-files-dark.svg"><img src="badges/system-files-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

### [timesync-daemon](https://github.com/adelmonte/timesync-daemon)

A small NTP/NTS client that keeps the system clock right. One binary, one optional config file.

- Moves the clock only when most servers agree
- Checks again right after a resume from suspend
- Keeps only the right to set the clock

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/timesync-daemon-dark.svg"><img src="badges/timesync-daemon-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

### [ukigen](https://github.com/adelmonte/ukigen)

Builds unified kernel images and initramfs images. One binary does the work of ukify/eukify
and booster, with the same flags and the same output, plus its own initramfs init and UEFI stub.

```sh
ukigen                 # every installed kernel: initramfs + UKI straight onto the ESP
ukigen list            # what it would build, and where
eukify build ...       # symlink: byte-identical output to ukify
booster build ...      # symlink: byte-identical images to booster 0.13
```

- Initramfs + UKI written to the ESP in about 0.2 s
- The init is 1.5 MB instead of booster's 18 MB
- LUKS, LVM and mdraid built in; TPM, FIDO2, SSH unlock, plymouth and more are optional features

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/ukigen-dark.svg"><img src="badges/ukigen-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the AUR: [`ukigen`](https://aur.archlinux.org/packages/ukigen)

## Terminal

### [audio-tui](https://github.com/adelmonte/audio-tui)

A mixer and control panel for PipeWire. It covers what pavucontrol does, plus device
renaming, virtual devices, sample rate and WirePlumber's per-app memory.

<img src="screenshots/audio-tui.png" width="720" alt="audio-tui">

- Volume, mute and routing for apps, outputs and inputs, with live level meters
- Card profiles, including Bluetooth codecs
- Virtual devices: combined output, loopback, echo cancellation, noise suppression, equalizer

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/audio-tui-dark.svg"><img src="badges/audio-tui-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the PKGBUILD in the repo

### [bluetooth-tui](https://github.com/adelmonte/bluetooth-tui)

A Bluetooth manager for BlueZ.

<img src="screenshots/bluetooth-tui.png" width="720" alt="bluetooth-tui">

- Paired and nearby devices in one list, with battery level and signal strength
- Pair, connect, trust, block, rename and forget devices
- Built-in pairing agent; event-driven over D-Bus, nothing polls

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/bluetooth-tui-dark.svg"><img src="badges/bluetooth-tui-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the PKGBUILD in the repo

### [file-browser-tui](https://github.com/adelmonte/file-browser-tui)

A Dolphin-like file manager for [kitty](https://sw.kovidgoyal.net/kitty/), with real
thumbnails and your icon theme drawn through kitty's graphics.

<img src="screenshots/file-browser-tui.png" width="720" alt="file-browser-tui">

- Icons, Compact and Details views, tabs and split view, a places sidebar
- Click, drag, box-select and right-click menus; every action also has a shortcut
- With [xdg-desktop-portal-tui](https://github.com/adelmonte/xdg-desktop-portal-tui), it is also the Open and Save dialog for Firefox and other programs

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/file-browser-tui-dark.svg"><img src="badges/file-browser-tui-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the AUR: [`file-browser-tui`](https://aur.archlinux.org/packages/file-browser-tui), [`xdg-desktop-portal-tui`](https://aur.archlinux.org/packages/xdg-desktop-portal-tui)

### [lanlink](https://github.com/adelmonte/lanlink)

A small KDE Connect alternative: a daemon and a TUI in one binary, with no KDE or GNOME
libraries. It speaks the KDE Connect protocol, so it pairs with the
[lanlink Android app](https://github.com/adelmonte/lanlink-android), the stock KDE Connect
app and other machines running lanlink.

<img src="screenshots/lanlink.png" width="720" alt="lanlink">

- Files, links and text both ways, and the clipboard on request
- Browse the phone's storage over sshfs; the phone controls desktop media players
- Remote mouse and keyboard in either direction, on any Wayland compositor

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/lanlink-dark.svg"><img src="badges/lanlink-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the AUR: [`lanlink`](https://aur.archlinux.org/packages/lanlink)

### [music-tui](https://github.com/adelmonte/music-tui)

A music player for a local library, with album art in kitty.

<img src="screenshots/music-tui.png" width="720" alt="music-tui">

- Album artist / album / track browser, queue, playlists and gapless crossfade
- Optional Spotify library import and Explore tab, streamed through YouTube with no accounts
- Companion app: [music-android](https://github.com/adelmonte/music-android)

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/music-tui-dark.svg"><img src="badges/music-tui-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the AUR: [`music-tui`](https://aur.archlinux.org/packages/music-tui)

### [nattop](https://github.com/adelmonte/nattop)

A process and system monitor in the spirit of htop, with network, disk, GPU and system tabs.

<img src="screenshots/nattop.png" width="720" alt="nattop">

- CPU, memory, network, disk and GPU graphs above every tab, in real pixels in kitty and Ghostty
- Readable columns and states, a signal menu that says what each signal will do, and no F-keys
- GPU use per process on Intel `xe` and `i915` and AMD `amdgpu`

The Blood rewrite, [nattop-blood](#nattop-blood), is the version that gets the work now.

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/nattop-dark.svg"><img src="badges/nattop-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the PKGBUILD in the repo

### [natvim](https://github.com/adelmonte/natvim)

A small modal text editor for the terminal, with no plugins and no runtime dependencies.

- Vi keys for the part of vi worth knowing, and a CUA mode for everything else
- File tree, symbol outline, tabs and fuzzy finder
- Every command has a description, and typing part of it finds the command

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/natvim-dark.svg"><img src="badges/natvim-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the build file in the repo

### [network-tui](https://github.com/adelmonte/network-tui)

A NetworkManager client. It covers what nmtui does, with a keyboard and mouse interface.

<img src="screenshots/network-tui.png" width="720" alt="network-tui">

- Wi-Fi scanning, hidden networks, hotspot and QR code sharing
- Ethernet, WireGuard, VPN, VLAN, bridge and bond connections, with a full connection editor
- Built-in password agent; works with the iwd backend

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/network-tui-dark.svg"><img src="badges/network-tui-light.svg" height="20" alt="language, stars and forks"></picture>

Install with the PKGBUILD in the repo

### [Simple Package Manager](https://github.com/adelmonte/Simple_Package_Manager)

An fzf interface for pacman and yay: browse, search and select packages with live previews.

<img src="screenshots/simple-package-manager.png" width="720" alt="Simple Package Manager">

- Install, remove, update and downgrade (through the Arch Linux Archive)
- Orphans, dependencies, cache, ALPM hooks and .pacnew/.pacsave files
- pacman.conf and repository settings without a text editor

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/Simple_Package_Manager-dark.svg"><img src="badges/Simple_Package_Manager-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the AUR: [`spm-arch`](https://aur.archlinux.org/packages/spm-arch)

## Other

### [langis](https://github.com/adelmonte/langis)

A Signal client library in Rust with no UI, and the backend of
[langis-gui](https://github.com/adelmonte/langis-gui). Unofficial.

- Linking, messaging, groups, attachments, calls and sync, in an encrypted store
- Bring your own interface: egui, GTK, Qt, a TUI or a bot
- Follows Signal Desktop's behavior, with 578 tests

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/langis-dark.svg"><img src="badges/langis-light.svg" height="20" alt="language, stars and forks"></picture>

Install as a Cargo dependency from the repo

### [llm-cli](https://github.com/adelmonte/llm_cli)

Chat with LLMs through any OpenAI-compatible API, and let them run commands after you confirm.

<img src="screenshots/llm-cli.png" width="720" alt="llm-cli">

- Markdown rendering with bat, mdcat or rich
- Switch models on the fly with fzf
- Knows the date, distro, shell and editor

<picture><source media="(prefers-color-scheme: dark)" srcset="badges/llm_cli-dark.svg"><img src="badges/llm_cli-light.svg" height="20" alt="language, stars and forks"></picture>

Install from the repo

## Older

- [x11_shake_to_magnify_cursor](https://github.com/adelmonte/x11_shake_to_magnify_cursor): shake the mouse to make the cursor big, for X11.
