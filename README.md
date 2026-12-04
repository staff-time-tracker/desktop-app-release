<div align="center">

# Staff Time Tracker

**Desktop app for tracking staff work hours.**

[![Latest release](https://img.shields.io/github/v/release/staff-time-tracker/desktop-app-release?label=latest&sort=semver)](https://github.com/staff-time-tracker/desktop-app-release/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/staff-time-tracker/desktop-app-release/total)](https://github.com/staff-time-tracker/desktop-app-release/releases)
![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux%20%7C%20macOS-blue)

[**Download the latest version →**](https://github.com/staff-time-tracker/desktop-app-release/releases/latest)

</div>

---

This repository holds the official installers of the Staff Time Tracker desktop app. Every
release has its installers under **Assets**. Once the app is installed, it updates itself.

## Download

Open the [latest release](https://github.com/staff-time-tracker/desktop-app-release/releases/latest)
and pick the file for your computer (`<version>` is the release number, for example `1.3.1`):

| System | File | Best for |
|---|---|---|
| **Windows** 10 / 11 (64-bit) | `StaffTimeTracker-Setup-<version>.exe` | All Windows users |
| **Linux** (any distribution) | `StaffTimeTracker-<version>.sh` | Simplest Linux install, no admin rights |
| **Linux** (any distribution) | `StaffTimeTracker-<version>.AppImage` | Running without installing |
| **Ubuntu / Debian** | `staff-time-tracker_<version>_amd64.deb` | System-wide install |
| **Fedora / RHEL / openSUSE** | `staff-time-tracker-<version>.x86_64.rpm` | System-wide install |
| **macOS** 10.15 or newer | `StaffTimeTracker-<version>-arm64.dmg` (Apple silicon)<br>`StaffTimeTracker-<version>-x64.dmg` (Intel) | Releases that include macOS |

## Installation

### Windows

1. Download `StaffTimeTracker-Setup-<version>.exe`.
2. Double-click it. The app installs for your user and starts by itself.

> If Windows SmartScreen says *"Windows protected your PC"*, click **More info**, then
> **Run anyway**.

### Linux: one-line install (recommended)

Run this in a terminal. It downloads the newest version and installs it for your user, with no
`sudo` needed:

```bash
curl -fsSL https://github.com/staff-time-tracker/desktop-app-release/releases/latest/download/install.sh | sh
```

This adds **Staff Time Tracker** to your app menu and a `stafftimetracker` command. To install
from a downloaded file instead, run `sh StaffTimeTracker-<version>.sh`.

### Linux: Ubuntu / Debian package

```bash
sudo apt install ./staff-time-tracker_<version>_amd64.deb
```

### Linux: Fedora / RHEL package

```bash
sudo dnf install ./staff-time-tracker-<version>.x86_64.rpm
```

### Linux: AppImage

```bash
chmod +x StaffTimeTracker-<version>.AppImage
./StaffTimeTracker-<version>.AppImage
```

### macOS

1. Download the `.dmg` for your Mac. Pick **arm64** for Apple silicon (M1 or newer) and **x64**
   for Intel. To check which one you have, open the Apple menu → **About This Mac**.
2. Open the `.dmg` and drag **StaffTimeTracker** into **Applications**.
3. Start it from Applications. The app is signed and notarized by Apple.

## Updates

The app checks this repository for new versions and **updates itself**. You only install it once
per computer. If you used the `.deb` or `.rpm` package, you can also install a newer package
the same way over the old one.

## System requirements

| System | Minimum |
|---|---|
| Windows | Windows 10 or 11, 64-bit |
| macOS | macOS 10.15 Catalina or newer, Intel or Apple silicon |
| Linux | 64-bit (x86_64), glibc 2.25 or newer (for example Ubuntu 18.04+, Debian 10+, Fedora 26+), X11 or GNOME on Wayland |

An internet connection is needed to sign in and to send tracked time.

## Uninstall

| Installed with | How to remove |
|---|---|
| Windows setup | **Settings → Apps → Installed apps → StaffTimeTracker → Uninstall** |
| Linux one-line install or `.sh` | `curl -fsSL https://github.com/staff-time-tracker/desktop-app-release/releases/latest/download/install.sh \| sh -s -- --uninstall` |
| `.deb` | `sudo apt remove staff-time-tracker` |
| `.rpm` | `sudo dnf remove staff-time-tracker` |
| macOS | Drag **StaffTimeTracker** from **Applications** to the Trash |

## Verifying a download

Every release includes `latest.yml` (Windows), `latest-linux.yml` (Linux) and, when present,
`latest-mac.yml` (macOS). Each one lists the SHA-512 checksum of its installers. The app's
updater checks these checksums before it installs an update.

## Support

For questions about your account, your tracked time or your organization's settings, please contact
your organization's administrator.

---

<div align="center">

Copyright © 2025-2026 Staff Time Tracker. All rights reserved.

[![Made with Slint](https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-whitebg.png)](https://slint.dev)

</div>
