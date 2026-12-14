# Features

This page lists what Photo Workroom does, grouped by the job you are doing. For a walk through a first shoot, start with [Getting started](getting-started.md).

- [Browse and preview](#browse-and-preview)
- [Cull](#cull)
- [Auto Cull](#auto-cull)
- [Caption](#caption)
- [Code Replacements](#code-replacements)
- [Bring photos in](#bring-photos-in)
- [Receive photos](#receive-photos)
- [Find photos](#find-photos)
- [Organizer](#organizer)
- [Fix dates, files and metadata](#fix-dates-files-and-metadata)
- [Locations](#locations)
- [Deliver](#deliver)
- [Storage](#storage)
- [Darkroom](#darkroom)

## Browse and preview

Open a folder as a contact sheet: one cell per photo, each showing its stars, color class and tag. A RAW file and its JPEG show as one cell when **View > Combined Images** is on. Larger Thumbnails and Smaller Thumbnails change the cell size.

Photo Workroom opens these formats: DNG, CR2, CR3, NEF, NRW, ARW, RAF, ORF, RW2, PEF, SRW, 3FR and IIQ RAW files, plus JPEG, TIFF, PNG, HEIC, HEIF, WebP, AVIF, GIF and PSD. Video clips appear in the sheet, and **Select > Select Videos** picks them.

- **Tabs and windows.** Each folder is a contact sheet in a tab. Open several tabs and windows, and use **File > Open Recent** to return to a folder.
- **Favorites, Explorer and Network.** Favorites keeps the folders you return to. Explorer browses every disk and card. Network lists the file servers and NAS drives on your network.
- **Preview.** **View > Preview** shows a photo large, with a filmstrip of the sheet and a control panel holding the histogram, EXIF data, voice-memo transcript and edits.
- **Slide show.** **View > Slide Show** plays the selected photos full screen. **Live Slide Show** watches a folder and shows new photos as they arrive. Set the interval from 0.01 to 3600 seconds, text drawn over each slide, transitions, background color and shuffle.
- **Cache.** Thumbnails and other work are kept on disk and in memory, so a folder you have opened before comes up faster. Settings > Performance > Caching sets the cache location and size.

## Cull

![The contact sheet with stars, color classes and tags](images/contact-sheet-dark.png)

Each photo carries three marks that do not affect one another.

- **Tag.** Press `T`.
- **Star rating.** 1 to 5 stars. Click a star under the thumbnail or use **Photo > Set Rating**.
- **Color class.** One of eight, set with the digit keys `1` to `8`. They are named Red, Yellow, Green, Blue, Purple, Cyan, Brown and Trash. Rename them and change their colors in Settings, or load one of six built-in name sets.

Marks are written to the photo's own metadata, or to the sidecar file next to a RAW, so they survive closing the folder. **Edit > Undo** reverses the last marking. **Photo > Rotate** and **Mirror** change the stored orientation without touching the pixels.

Use the **Select** menu to gather photos by mark: tagged, untagged, a color class, a star rating, rotated, cropped, with GPS, RAW or video. **View > Show Tagged** hides everything else.

## Auto Cull

Auto Cull sorts a folder into four buckets: Rejects, Review, Keepers and Best. Open it from **View > Tool Windows > Auto Cull**.

Choose what to look for:

- **Type of photography.** General, Sports, Editorial, Landscape, Birds, Animals, Portrait or Studio. Each type has its own starting checks and its own thresholds.
- **Strictness.** Lenient, Moderate or Strict.
- **Select checks.** Subject focus, Eye focus, Only photos with eyes, and Eyes open. Each focus check takes a level from soft to sharp. **Count my marks** lets your tags, ratings and voice notes count toward a keeper.
- **Reject checks.** Exposure issues, Misfires (black or blank frames) and Documents (a receipt, a screen of text).

Choose **Analyze**. Checking never changes your photos. Click any photo to see its subject focus score, eye focus score, whether the eyes are open, and the result. The Select buttons for rejects, review, keepers and best select those photos on the sheet.

Then choose where the results go. For keepers and rejects separately, set a tag, a star rating and a color class, or leave each as is. Keepers can be every keeper or only the best of each burst. Optionally include the keepers in your Organizer and remove the rejects from it. The files stay on disk. Review photos are left as they are. Nothing is written until you choose **Apply**.

## Caption

**Metadata > Metadata (IPTC) Info** (or `I`) edits a photo's IPTC fields: headline, caption, keywords, credit and the rest. The list on the left names each category and how many of its fields are filled in. **Save & Next** writes the fields and moves to the next photo.

![IPTC Info](images/iptc-info.png)

- **Date and time.** Up and down buttons inside the date and time fields step the value. The time field stays blank for a photo with no capture time.
- **Resizable fields.** Drag a field to the height you want. Photo Workroom remembers the size.
- **Presets.** Save the fields you have filled in under a name and fill them in again on another photo.
- **Metadata template.** **Metadata > Metadata (IPTC) Template** holds the values that are the same across a shoot, such as photographer, copyright line, event and city. Each field has an Apply box, so only ticked fields are written, and a + box that adds to what the photo already has instead of replacing it. **Apply Metadata Template** writes it to the selected photos. Ingest can apply it as the photos arrive.
- **Keywords.** The Keywords panel keeps a master list of the words you use most. The Structured Keywords panel browses a vocabulary arranged in levels, such as country, state, city.
- **Find and Replace.** **Edit > Find and Replace** changes text in file names and metadata across many photos, with case, whole-word and regular-expression options.
- **Rename.** **File > Rename** builds file names from a template such as `Wedding_{datesort}_{seqn}`, previews every name, and can be undone.

## Code Replacements

A code replacement is a short code that turns into longer text as you type. Type the delimiter, the code, then the delimiter again. With the default slash, `/fcc/` becomes the full team name. A code is case sensitive, and `/code#2/` gives the second column of a row. Codes work in captions, file names and folder names.

The Codes tool window is the whole library: your own files, then team rosters grouped by tier, league and team. Open a file to edit it as one grid.

- **Every field is editable.** Code, replacement text, extra columns and position are all cells you can change, for people and for the team rows beneath them.
- **Add and remove.** The footer has **+ Person**, **+ Code**, **+ Field**, **Remove** and **Reset Cell**.
- **Your edits win.** **Download Again** refreshes a roster from its source and updates only the fields you never touched.
- **Import and export.** Import a tab-separated text file, a CSV file or an Excel workbook. The first column is the code and each later column is a replacement. Export a table as text, CSV or Excel.
- **Headshots.** A roster can carry a picture for each person. Add your own from a file, up to 16 MB. When you caption, hover a headshot to enlarge it and check that the code you typed is the person you meant. Headshots are for display only and are never written into the replacement text.

## Bring photos in

**File > Ingest** copies photos from cards and folders into your own folders.

- **Verified copies.** Each copy is checked against the original.
- **Incremental.** A card you have ingested before gives up only the photos it has not given before.
- **Two destinations.** Write a second copy to another drive.
- **Folders.** Keep one folder, keep source folder names, or preserve the whole source tree. Name the destination with a dated folder, a name, or both.
- **Rename and tag.** Rename with a template such as `Job_{seqn}` and apply a metadata template to every copy. A RAW and JPEG pair, with its sidecar files, is renamed and counted together.
- **Filters.** Copy locked or unlocked photos, RAW or non-RAW, and raw, log or standard video.
- **After the copy.** Open contact sheets during or after, unmount the card, or erase it. Erase deletes only photos whose copy was verified and are not locked, and it cannot be undone.
- **Presets.** Save every setting in the window under a name. **Auto Ingest** starts as soon as a card is mounted.

Ingest, export and other file jobs run as chores. If the app quits during one, the next launch lists it under Interrupted Chores and lets you recover it or skip it. Recovering never replaces or deletes a file that is there now.

## Receive photos

**Live Ingest** (File > Live Ingest) watches folders, including three levels of subfolders, and moves each photo out as soon as it has fully arrived. A RAW, HEIF, TIFF or video file waits until its size and time stamp have stayed unchanged for a number of seconds you set, 30 by default. A JPEG moves as soon as it ends properly. It can wait for a RAW and JPEG pair so both get the same sequence number. Use it when a camera sends photos by cable or wireless transfer while you shoot.

**Host FTP** (File > Host FTP) lets cameras and phones on your network send photos to your computer. Add a shooter for each photographer. Each gets a login, a generated password and a destination folder, plus a rename template, a metadata template and a sequence counter of their own. Uploads pass through the same pipeline as Live Ingest. Each file waits in the app's cache until it is complete, so nothing half-sent lands in your folder, and a file still waiting after 72 hours is moved to the Trash.

## Find photos

Sort by capture time, modification time, file name, color class or rating, or build one of ten custom sorts from one or two fields. **Make Arrangement** freezes the order so you can drag photos into place. Filter by stars, color class and tag, show only tagged, untagged, selected or all photos, and search by file name, caption or keyword. None of it changes your files or your marks.

## Organizer

The Organizer gathers photos from many folders and drives into one searchable library, so you can search across everything without opening each folder.

- **One window.** Organizers, Scan & Sync, Shared Folders, Searchable Fields and Preferences are pages down the side of a single Organizer window.
- **A short menu.** Include, Remove and Add to Collection act on the selected photos. Scan Folders and Sync update the library. Map Location Search searches by map location. Organizer Status shows what is running. Removing photos from an organizer never deletes the files.
- **Live results.** Results, sort and filter values, counts and the Browse tree refresh while a scan or sync runs. A search tab keeps filling, and the text caret stays in the query field.

## Fix dates, files and metadata

The Tools menu changes many photos at once.

- **Capture dates.** **Adjust Capture Dates and Times** shifts every photo by an amount, or sets them from a clock photo.
- **Camera clocks.** **Sync Camera Clocks** sets every ticked camera on USB or the network from this computer's clock.
- **Metadata.** Update IPTC/XMP, Convert IPTC Text Encodings, Delete Metadata, Mask/Unmask, Remap color classes to stars or stars to color classes, and Remove Crops.
- **Files.** Apply Rotation to JPEGs without recompressing them, Change Resolution, Embed ICC Profile into JPEGs, Extract JPEG Previews from RAW Photos, and Trim Data After End of JPEGs.

Each file job shows what it will rewrite before you choose Run.

## Locations

**Metadata > Set GPS Coordinates** places photos by clicking a map, typing latitude and longitude, pasting from the clipboard or using the computer's current location. Add altitude and camera heading if you have them. **Import GPS Coordinates** matches photos to a GPS log. **Reverse Geocode** turns coordinates into place names. The Map tool window shows the selected photos as pins, up to 50 at a time.

## Deliver

Deliver jobs act on the selected photos and run as chores.

- **Export.** Build a web gallery from the Classic, Selections or Scrolling templates or your own, a Basic Gallery, a text or XML list of metadata, or a Google Earth file.
- **Upload and FTP.** Send to FTP, FTP v6 (IPv6 and FTPS) and SFTP, or sign in to Dropbox or Google Drive in your browser. For a web account, choose the destination folder from the account's folders, shown in columns as in a file manager, where you can also make, rename and delete folders. Test Connection checks the login before you send. Box, PhotoShelter, Amazon S3, DF Studio, Flickr, PhotoDeck, SmugMug and Zenfolio are listed but are not available in the Alpha.
- **Server Browser.** For FTP, FTP v6 and SFTP, the Server Browser shows this computer and the server side by side, with a message log and a transfer queue. Drag files across to send them either way, make, rename and delete files and folders on both sides, compare the two folders and search the server. It is in the Connection pop-up for FTP and SFTP, even with no saved connection.
- **Email.** **Send Photos via Email**.
- **Save As.** Write JPEG, TIFF, Photoshop PSD or WebP copies. Set quality from 0 to 100, limit file size from 1 to 4096 MB, scale to fit a box, convert to sRGB and sharpen. Only TIFF and PSD hold 16 bits per channel.
- **Print.** Print contact sheets, or proofs with one photo per page.

## Storage

The Storage tool window shows what takes up the space on a disk or in a folder you choose. Click a disk to measure it: the result is drawn as a ring, with the folder you are looking at in the centre and what is inside it in rings around it, beside lists of the largest items and of space by file type. Go into a folder to look closer, and measure again only when you ask. Add what you no longer need to the Collector and move it all to the Trash in one step. Storage looks only at this computer's disks, and nothing is deleted until you confirm.

## Darkroom

Darkroom is how the app is laid out and how it looks.

![The Light theme](images/contact-sheet-light.png)

- **Tool windows.** Favorites, Explorer, Network, Organizer, Codes, Auto Cull, Chore, EXIF Data and others sit around the contact sheet in six places: two on the left, two along the bottom and two on the right. The bars at the window edges hold an icon for each. Drag a tool window by its icon or title row to move it.
- **View modes.** Each tool window can be Docked beside the sheet, Undocked as a flyout that hides when you click elsewhere, or a Window of its own that you can put on another screen.
- **Layouts.** **Window > Layouts > Save Current Layout As** keeps where every tool window is, which are open, their sizes and view modes. Store one as the default, or restore the factory layout.
- **Themes.** Dark, Medium, Light, or Match the system.
- **Appearance and accessibility.** In Settings > Appearance & Behavior > Accessibility, under Interface: Frosted glass, Reduce motion, Increase contrast and Control density (Default or Compact).
- **Hover icons.** The icons on the side bars animate when the pointer is over them.
