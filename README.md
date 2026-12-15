# Photo Workroom

![Photo Workroom: a contact sheet of a weekend shoot](docs/images/readme-banner.png)

Photo Workroom is a desktop app for sports photographers, photojournalists and event shooters who have to cull, caption and deliver a shoot on deadline. Open a card or a folder of RAW and JPEG files, mark the keepers, write the IPTC captions and send the pictures out, in one window and without importing into a catalog first.

## Download

Open the [latest release](../../releases/latest) and, under **Assets**, download the one file for your computer:

| Your computer | Download the file whose name | Requires |
| --- | --- | --- |
| A Mac | ends in **mac.pkg**: `Photo-Workroom-2026.12.416-alpha-mac.pkg` | macOS 13.4 (Ventura) or later, Apple silicon |
| A Windows PC | ends in **windows-x64.exe**: `Photo-Workroom-2026.12.416-alpha-windows-x64.exe` | Windows 10 version 22H2 or later, or Windows 11; 64-bit (x64) |

The other files on the release page are used by the app's own updater; you do not need them. Intel Macs are not supported. Activation and updates need an internet connection.

Both installers are step-by-step wizards. Follow [Installing on a Mac](docs/installing-macos.md) or [Installing on Windows](docs/installing-windows.md), then [Getting started](docs/getting-started.md). Once installed, the app finds new versions on this page and installs them for you. See [Updates](docs/updates.md).

## What you can do

**Cull.** Tag photos with `T`, give them 1 to 5 stars and one of eight color classes, and rotate them. The marks are saved in the photo's metadata, or in the sidecar file next to a RAW, so they are still there when you reopen the folder.

![The contact sheet with stars and color classes, in the dark theme](docs/images/contact-sheet-dark.png)

![Preview with the filmstrip and control panel](docs/images/preview.png)

**Cull automatically.** Auto Cull sorts a folder into Rejects, Review, Keepers and Best by checking focus, eyes, exposure, misfires and documents. Pick one of eight types of photography and one of three strictness levels. Checking changes nothing. You choose what to apply.

**Type less.** Code Replacements turn a short code such as `/fcc/` into longer text, such as a full team name, as you type. Keep a roster of players and teams, and type the code instead of the name.

![Code Replacements: a team roster with codes](docs/images/code-replacements.png)

**Caption.** Edit headline, caption, keywords and credit in IPTC Info, fill them from a metadata template, and move to the next photo with Save and Next.

![IPTC Info: field list, form and photo](docs/images/iptc-info.png)

**Ingest.** Copy from cards and folders to a primary destination and an optional second one. Each copy is checked against the original. A card you have ingested before gives up only its new photos. Rename with templates such as `Job_{seqn}`, apply a metadata template on the way, and optionally erase verified files from the card.

![The Ingest window](docs/images/ingest.png)

**Receive.** Live Ingest watches folders and files each photo the moment it has fully arrived. Host FTP lets cameras and phones on your network send photos straight to your computer, one login and one folder per photographer. Arriving files wait in the app's cache until they are complete, so a half-sent file never appears in your folder.

**Find.** Sort and filter by stars, color class, tag and metadata, and search by file name, caption or keyword. The Organizer searches photos from many folders and drives as one library.

![The Organizer browsing the shoot by rating](docs/images/organizer.png)

**Deliver.** Upload by FTP or SFTP, or sign in to Dropbox or Google Drive and send straight to the account. Pick the destination folder from the account's folders, shown in columns as in a file manager, and test the connection before you send. Box and PhotoShelter are not available in the Alpha. For FTP and SFTP, the Server Browser shows your computer and the server side by side, so you can send files either way and manage folders on both; open it from the Connection pop-up, with or without a saved connection. Export web galleries, metadata lists and Google Earth files, save resized JPEG, TIFF, PSD or WebP copies, print contact sheets or proofs, and run a slide show.

**Free up space.** Storage shows what fills a disk as a ring of folders, with lists of the largest files and of space by file type. Collect what you no longer need and move it to the Trash in one step. Nothing is deleted until you confirm.

**Set up your workspace.** Darkroom lays the app out as tool windows that dock in six places around the contact sheet or open as windows of their own. Save the arrangement as a layout, choose the Dark, Medium or Light theme or follow your system, and turn on frosted glass, reduced motion, increased contrast or compact controls. The app checks for new versions and installs them for you, after verifying each download.

![The contact sheet in the light theme](docs/images/contact-sheet-light.png)

The example photos in these pictures are CC0. Credits are in [PHOTO-CREDITS.md](PHOTO-CREDITS.md).

The [feature overview](docs/features.md) describes each of these.

## Alpha status

Photo Workroom is in alpha. Builds change often and some features are unfinished.

- **Hardware survey.** On first launch, and once for each new version, the app offers to send a one-time report of your computer's hardware, so performance work can target the machines people actually use. It covers the operating system, the processor (core layout and instruction sets), memory, graphics (graphics memory, driver and renderer), the drive (type and connection), the display (resolution, scaling and HDR), the network link type and the power mode. It includes no serial numbers, device names, file paths or network addresses. You see the values before anything is sent. The report carries the name on your license, so it is not anonymous. Choose No Thanks to send nothing.
- **Crash reports.** If the app quits unexpectedly, the next launch sends a crash report with the name on your license. Alpha builds do this whether or not you take the survey. A report holds a snapshot of the app's memory at the moment of the crash and the end of its log. Either can contain details of what you had open.

Photo Workroom writes metadata into your files. Keep a backup of anything you cannot replace.

## Help

- Questions and fixes: [FAQ and troubleshooting](docs/faq.md)
- Reporting a problem or requesting a feature: [open an issue](../../issues/new/choose) or email [contact+pw@chriscartermedia.com](mailto:contact+pw@chriscartermedia.com). See [Support](SUPPORT.md).
- Reporting a security problem: [Security policy](SECURITY.md)
- Legal: [Terms of Service and License Agreement](TERMS.md) and [Privacy Policy](PRIVACY.md)

## License

Photo Workroom is proprietary software. Copyright (c) 2026 Chris Carter Media. All rights reserved. The software may be used only under the license agreement shown in its installer. The documentation and images in this repository are covered by the same notice. The full agreement is the [Terms of Service and License Agreement](TERMS.md), and the data the app and its services collect is described in the [Privacy Policy](PRIVACY.md). See also [LICENSE](LICENSE).
