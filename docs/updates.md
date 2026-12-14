# Updates

Photo Workroom checks this repository for new versions and installs them from inside the app. You do not need to come back to this page.

## Check for an update

- Choose **Help > Check for Updates** to check right away.
- To set how often the app checks on its own, open **Settings**, choose **General**, and find **Updates**. **Check for updates** offers **Every Day**, **Every Week**, **Every Month** and **Never**. **Every Day** is the default. **Never** stops the automatic checks; **Check for Updates** in the Help menu still works.

When a newer version exists, the app asks: "A new version of Photo Workroom is available. Update Now?"

| Choice | What it does |
| --- | --- |
| **Update** | Closes Photo Workroom and installs the new version. |
| **Not now** | Closes the question until the next check. |
| **What's new** | Shows the release notes, with **Update** and **Skip This Version**. A skipped version is not offered on its own again, but **Check for Updates** still shows it. |

**Update** is unavailable while a Chore, Live Ingest or Host FTP is running. The question waits, and **Update** turns on when they finish.

## What happens when you choose Update

1. Photo Workroom closes. If Code Replacements or Quick Caption have unsaved edits, it asks to save them first.
2. The Photo Workroom Updater opens in its own small window and shows the new version, the download size and the progress. It downloads only the files that changed. You can cancel, and the next update continues where it stopped.
3. Every download is checked against the signed update list before anything is installed. A file that fails the check is discarded.
4. Photo Workroom opens again when the update is done or cancelled.

On a Mac where you are not an administrator, or where the app was installed by your organization, the updater asks for an administrator's password. On Windows, if Photo Workroom is installed for all users, Windows asks for permission once when you choose **Update**. Choosing **No** changes nothing.

Your settings, license and photos are not touched by an update.

## Install an update by hand

Download the installer for your computer from the [latest release](../../../releases/latest) and run it as described in [Installing on a Mac](installing-macos.md#update-or-reinstall) or [Installing on Windows](installing-windows.md#update-or-reinstall). This works when automatic checks are set to Never.

## Where updates come from

Each release in this repository carries the installers and a file named `appcast.json`. The app reads the appcast on the newest published release. A release that is a draft or is marked as a pre-release is not offered.

The appcast is signed. The app holds the matching public key and accepts only an appcast that verifies against it.
