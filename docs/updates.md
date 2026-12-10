# Updates

Photo Workroom checks this repository for new versions and installs them from inside the app. You do not need to come back to this page.

## Check for an update

1. Choose **Help > Check for Updates**, or **Help > Software Update** to open the settings.
2. In **Software Update**, set **Check for Updates** to **Every Day**, **Every Week**, **Every Month** or **Never**.
3. Choose **Check Now** to look immediately.

Automatic checks follow the schedule, and **Never** turns them off. A manual check from the Help menu always runs and always offers an available update.

When a newer version exists, a window offers it with four choices:

| Choice | What it does |
| --- | --- |
| **Update Now** | Downloads the update, verifies it, and starts the installer. |
| **Read Patch Notes** | Shows the release notes for that version. |
| **Skip This Version** | Stops the automatic prompt for this version. A newer version prompts again. |
| **Later** | Closes the window without installing. |

## What happens when you choose Update Now

1. The app downloads the installer for your computer from the release.
2. It checks the download against the signed update list: the file size, its SHA-256 checksum and the signature on the list itself. A file that fails any check is discarded, and nothing is installed.
3. The installer runs.

On a **Mac**, the verified installer package opens in macOS Installer. Follow the wizard as you did for the first install, then open Photo Workroom again.

On **Windows**, the verified installer runs without its wizard pages, and Photo Workroom reopens when it finishes. If you installed for all users, Windows asks for administrator approval first. If you installed for yourself only, it does not ask.

If the install is cancelled or fails, the app says so and your current version stays as it was. Your settings, license and photos are not touched by an update.

## Install an update by hand

Download the installer for your platform from the [latest release](../../../releases/latest) and run it as described in [Installing on a Mac](installing-macos.md#update-or-reinstall) or [Installing on Windows](installing-windows.md#update-or-reinstall). This works when automatic checks are set to Never.

## Where updates come from

Each release in this repository carries the installers and a file named `appcast.json`. The app reads the appcast on the newest published release. A release that is a draft or is marked as a pre-release is not offered.

The appcast is signed. The app holds the matching public key and accepts only an appcast that verifies against it.

## What an update never does

- It never installs anything until you choose **Update Now**.
- It never replaces a file that fails the size, checksum or signature check.
- It never changes your photos, sidecar files, settings or caches.
