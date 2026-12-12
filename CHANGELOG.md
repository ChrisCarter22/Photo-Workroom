# Changelog

Each release on the [Releases](../../releases) page carries its own notes. This file keeps them in one place, newest first. Versions use [semantic versioning](https://semver.org).

## 2026.12.306-alpha

First update to the alpha.

### Fixed

- Closing the app while a chore is running no longer hangs or crashes. Rating changes that had not finished are finished the next time you open the app.
- Preview and Info are locked only for the files a chore is changing. Rating, tagging and colour labels are never held up.
- The main window, Preview and Info paint faster.
- The manual pages match the menus.

## 2026.12.234-alpha

First public alpha.

### Install and update

- Installs through a wizard on both platforms: a macOS installer package and a Windows setup program. Administrator approval is requested in the installer, not in the app.
- Windows setup offers four optional tasks: a desktop icon, a firewall rule so a camera on your network can send photos to this PC (off by default), Explorer right-click commands, and registration in Default Apps.
- Updates come from this repository. The app verifies size, checksum and signature before it installs anything.
- License key activation.

### Darkroom

- Tool windows dock in six places around the contact sheet, and each can be docked, undocked or opened in its own window.
- Save, restore and reset window layouts.
- Four themes: Dark, Medium, Light and Match the system. Options for frosted glass, reduced motion, increased contrast and compact controls.
- Toolbar and tool-window icons animate under the pointer.

### Culling and captioning

- Auto Cull sorts a folder into Rejects, Review, Keepers and Best for eight types of photography at three strictness levels. Nothing changes until you choose Apply.
- IPTC Info has date and time steppers, and resizable fields.
- Code Replacements are one editable grid. Every field of a team file can be changed, and Download Again keeps your edits. Hover a headshot to enlarge it.
- The Organizer is one window with its own pages, a shorter menu, and results that refresh while a scan runs.

### Alpha builds

- A one-time hardware survey on first launch, and automatic crash reports. See [Alpha status](README.md#alpha-status).
