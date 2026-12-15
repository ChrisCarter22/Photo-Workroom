# FAQ and troubleshooting

- [Installing](#installing)
- [License and activation](#license-and-activation)
- [Cards, ingest and receiving photos](#cards-ingest-and-receiving-photos)
- [Marks, captions and codes](#marks-captions-and-codes)
- [Updates](#updates)
- [Settings, cache and data](#settings-cache-and-data)
- [Alpha data collection](#alpha-data-collection)

## Installing

**macOS says the installer cannot be opened or verified.**
The download is damaged or was not made by this project. Delete it and download `Photo-Workroom-2026.12.415-alpha-mac.pkg` again from the [latest release](../../../releases/latest).

**The Mac installer asks for a password.**
That is the administrator approval for installing into `Applications`. It happens once, in the installer. Photo Workroom never asks for an administrator password afterward.

**The installer says it cannot install on this Mac.**
Photo Workroom needs macOS 13.4 or later on an Apple silicon Mac. Intel Macs are not supported. Check under Apple menu > About This Mac.

**The Windows installer does not start, or reports an unsupported version.**
Photo Workroom needs 64-bit Windows 10 version 22H2 (build 19045) or later, or Windows 11. Check under Settings > System > About.

**Windows shows a SmartScreen warning.**
The Windows installer is not signed yet, so Windows reports an unknown publisher. Make sure the file came from this repository's Releases page. Then choose **More info** and **Run anyway**.

**I do not have administrator rights on Windows.**
Choose **Install for me only** when the installer asks who the program is for. It needs no administrator approval. Leave the camera option unticked, because adding the firewall rule needs approval.

**Windows Firewall asks about Photo Workroom.**
It appears when something on your network first connects, such as a camera sending photos to Host FTP. Allow it on private networks.

## License and activation

**My license key will not activate.**
Activation needs an internet connection. Check that you pasted the whole key with no extra spaces. If it still fails, email [contact+pw@chriscartermedia.com](mailto:contact+pw@chriscartermedia.com) with the message the license window shows. Do not post your key publicly. See [Support](../SUPPORT.md).

## Cards, ingest and receiving photos

**My card is not listed in Ingest.**
Choose **Rescan** in the Ingest window. On a Mac, check that macOS has allowed Photo Workroom to access removable volumes under System Settings > Privacy & Security. You can review the other permissions from **Help > Setup & Permissions**.

**Ingest copied photos I had already copied.**
**Incremental Ingest: copy new photos only** recognizes a photo when the same card has given the same file, with the same size and time stamp, before. Check that the option is on.

**Can Ingest erase my card?**
Only if you tick **Erase Source Disk(s) after Ingest**. It deletes only photos whose copy was verified and that are not locked. It cannot be undone, so check the destination first.

**The app quit while a job was running.**
On the next launch, Interrupted Chores lists each unfinished job. **Recover** finishes it as planned. **Skip** keeps what was done and stops. Neither replaces or deletes a file that is there now.

**Live Ingest has not moved a photo.**
RAW, HEIF, TIFF and video files wait until their size and time stamp have been unchanged for the **Non-JPEG wait**, which is 30 seconds by default. A JPEG moves when it ends properly. If your camera writes JPEGs that never end properly, turn on **JPEG wait**. Live Ingest only watches three levels of subfolders below a source folder.

**A camera cannot connect to Host FTP.**
Check the following.

- The camera and the computer are on the same network.
- The camera uses the shooter's login (3 to 32 letters, digits, dots, dashes or underscores) and the password from the Host FTP window (8 or more characters, no spaces).
- On Windows, the camera firewall rule is installed (the installer's camera option) or you allowed Photo Workroom on private networks. The rule opens TCP ports 21 and 50000 to 50100.
- On a Mac, macOS has allowed Photo Workroom to use the local network.

## Marks, captions and codes

**Where are my stars, tags and color classes stored?**
In the photo's own metadata, or in the sidecar file next to a RAW. Close the folder and reopen it, and they are still there.

**A folder does not show photos I just added.**
Choose **View > Refresh**, or **View > Rescan** to read the folder again.

**A code does not expand.**
Type the delimiter, the code and the delimiter again. The delimiter is a slash unless you changed it in the Code Replacements settings. Codes are case sensitive, so `/FCC/` and `/fcc/` are different. A code that does not exist stays as you typed it. If two files define the same code, the file loaded later wins.

**Why did Auto Cull put a photo in Review?**
Click the photo to see its subject focus score, eye focus score, eyes-open state and result. Raise or lower **Strictness**, or change **Type of photography**, and choose **Analyze** again. Checking never changes your photos, so you can run it as often as you like.

## Updates

**The update says it was not installed.**
The message reads "The update was not installed. Photo Workroom is unchanged." followed by the reason. The install was cancelled or the installer could not start. Choose **Help > Check for Updates** and try again, or install by hand. See [Updates](updates.md#install-an-update-by-hand).

**I chose Skip This Version and want it back.**
Choose **Help > Check for Updates**. A manual check still shows a skipped version.

## Settings, cache and data

**Where does Photo Workroom keep its files?**

| | Mac | Windows |
| --- | --- | --- |
| Settings, organizers, code replacements, license | `~/Library/Application Support/Photo Workroom` | `%APPDATA%\Photo Workroom` |
| Cache and logs | `~/Library/Caches/Photo Workroom` | `%LOCALAPPDATA%\Photo Workroom` |

Photos are never moved. They stay where you opened them.

**The cache is large.**
Choose **File > Settings**, then Performance > Caching. Set the **Disk Cache size**, choose **Empty Now**, or turn on **Empty Disk Cache on Quit**. The cache holds thumbnails and can be rebuilt.

**How do I reset everything?**
Choose **File > Manage Settings > Reset All Settings**.

## Alpha data collection

**What does the hardware survey send?**
One report of your operating system, processor (core layout and instruction sets), memory, graphics (graphics memory, driver and renderer), drive (type and connection), display (resolution, scaling and HDR), network link type and power mode, with the name on your license. It includes no serial numbers, device names, file paths or network addresses. You see the values before you choose **Send**. See [Alpha status](../README.md#alpha-status).

**Can I turn crash reports off?**
Not in alpha builds. They send a crash report with the name on your license whether or not you take the survey. There is no setting for it. If that is a problem for you, wait for a later build.

**What does the app send, and to whom?**
The [Privacy Policy](../PRIVACY.md) lists every connection the app makes and what stays on your computer.
