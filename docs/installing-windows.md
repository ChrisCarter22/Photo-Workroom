# Installing on Windows

Photo Workroom installs with a setup wizard. This takes about a minute and does not need an administrator account unless you choose one of the two options noted below.

## Before you start

- 64-bit Windows (x64): Windows 10 version 22H2 (build 19045) or later, or Windows 11. To check, open Settings > System > About.
- Your license key, ready to paste in on first launch.

## Install

1. Open the [latest release](../../../releases/latest) and download `Photo-Workroom-2026.12.416-alpha-windows-x64.exe` from the Assets list.
2. Run the file. The installer is not signed yet, so Windows may show an unknown-publisher warning. Choose **More info**, then **Run anyway**.
3. If Windows asks who the program is for, choose **Install for me only** to install without administrator rights, or **Install for all users** to install under `Program Files`. The second choice asks for administrator approval.
4. Read the license, choose **I accept the agreement**, and choose **Next**.
5. Keep the install folder or choose another. For one user the default is a folder under `%LOCALAPPDATA%\Programs`.
6. Choose the additional tasks (below), then **Next** and **Install**.
7. On the last page, leave **Launch Photo Workroom** ticked and choose **Finish**.

You can delete the downloaded `.exe` afterward.

## Additional tasks

| Task | Default | What it does |
| --- | --- | --- |
| Create a desktop icon | Off | Adds a shortcut to your desktop. |
| Let a camera on the same network send photos straight to this PC | Off | Adds a Windows Firewall rule so a camera or phone can send photos to [Host FTP](features.md#receive-photos). Windows shows one administrator prompt for it. |
| Add "Open with Photo Workroom" and "Open folder in Photo Workroom" to Windows Explorer | On | Adds both commands to the right-click menu. |
| Register Photo Workroom in Windows Default Apps and "Open with" | On | Lists the app for supported photo formats. It does not change your current default app. |

The camera rule allows inbound TCP ports 21 and 50000 to 50100 to `photoworkroom.exe`, on private networks only. Leave the box unticked if you do not use Host FTP. If you use it later without having ticked the box, Windows shows its own firewall prompt the first time. Allow it on private networks.

The installer registers these formats for Open with: DNG, CR2, CR3, NEF, NRW, ARW, RAF, ORF, RW2, PEF, SRW, 3FR, IIQ, JPEG, TIFF, PNG, HEIC, HEIF, WebP, AVIF, GIF and PSD.

## Start the app

Open `Photo Workroom` from the Start menu. On first launch you will see:

- **Hardware Survey.** Choose **Yes** to review the values and send them, or **No Thanks**. [Alpha status](../README.md#alpha-status) lists what it covers.
- **License.** Enter your license key when the license window asks for it. Activation needs an internet connection.
- **Setup & Permissions.** A short guide that checks system permissions and file-manager integration. Nothing in it is required to browse a folder. Choose **Skip for Now** if you want to come back later. It reopens from Help > Setup & Permissions.
- **Tour.** A tour opens five sample photos. Press Esc to leave it. Replay it from Help > Getting Started.

## Update or reinstall

To install a newer version, run the new installer. It closes Photo Workroom if it is running, replaces the files and keeps your settings. The app also updates itself. See [Updates](updates.md).

## Uninstall

Open Settings > Apps > Installed apps, choose **Photo Workroom**, then **Uninstall**. The uninstaller removes the camera firewall rule too.

Uninstalling keeps your settings and caches so a reinstall picks up where you left off. To remove them, delete:

- `%APPDATA%\Photo Workroom`
- `%LOCALAPPDATA%\Photo Workroom`

Your photos are never moved or deleted by an uninstall.

## If something goes wrong

See [FAQ and troubleshooting](faq.md#installing).
