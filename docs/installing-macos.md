# Installing on a Mac

Photo Workroom installs through a standard macOS installer package. This takes about a minute.

## Before you start

- A Mac with Apple silicon (M1 or later). Intel Macs are not supported.
- macOS 13.4 (Ventura) or later. To check, choose Apple menu > About This Mac.
- Your license key, ready to paste in on first launch.

## Install

1. Open the [latest release](../../../releases/latest) and download `Photo-Workroom-2026.12.412-alpha-mac.pkg` from the Assets list.
2. Double-click the file. macOS Installer opens.
3. Choose **Continue** on the introduction page.
4. Read the license and choose **Continue**, then **Agree**.
5. Choose the disk to install on. Photo Workroom goes into that disk's `Applications` folder.
6. Choose **Install**. If macOS asks for an administrator's name and password, enter it. This is the only place the install asks.
7. When the summary page appears, choose **Close**. You can delete the `.pkg` file.

The installer is signed and notarized by Apple. If macOS says it cannot verify the file, the download is damaged or was not made by this project. Delete it and download it again from the release page.

## Start the app

Open `Photo Workroom` from the `Applications` folder or from Launchpad. On first launch you will see:

- **Hardware Survey.** Choose **Yes** to review the values and send them, or **No Thanks**. [Alpha status](../README.md#alpha-status) lists what it covers.
- **License.** Enter your license key when the license window asks for it. Activation needs an internet connection.
- **Setup & Permissions.** A short guide that checks system permissions and file-manager integration. Nothing in it is required to browse a folder. Choose **Skip for Now** if you want to come back later. It reopens from Help > Setup & Permissions.
- **Tour.** A tour opens five sample photos. Press Esc to leave it. Replay it from Help > Getting Started.

## Permissions

The installer is where administrator approval happens. Photo Workroom never asks for an administrator password after that.

The first time a feature needs something macOS protects, macOS shows its own **Allow** dialog. Choose **Allow** to use the feature. If you chose **Don't Allow**, turn it on later in System Settings > Privacy & Security.

| macOS asks about | When it appears |
| --- | --- |
| Removable volumes | Reading a memory card or external drive |
| Desktop and Documents folders | Browsing, ingesting or exporting there |
| Local network | Listing file servers, finding cameras to sync clocks, running Host FTP |
| Location | Choosing Current Location when setting GPS coordinates |
| Speech recognition | Transcribing a photo's voice memo in Preview |
| Finder | Choosing Edit Permissions, which asks Finder to open Get Info |

## Update or reinstall

To install a newer version, run the new installer. It replaces the old app and keeps your settings. The app also updates itself. See [Updates](updates.md).

## Uninstall

1. Quit Photo Workroom.
2. Drag `Photo Workroom` from the `Applications` folder to the Trash.
3. To remove settings too, delete these folders from your home folder:
   - `Library/Application Support/Photo Workroom`
   - `Library/Caches/Photo Workroom`
   - `Library/Preferences/com.photoworkroom.app.plist`

Your photos are never moved or deleted by an uninstall.

## If something goes wrong

See [FAQ and troubleshooting](faq.md#installing).
