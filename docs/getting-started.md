# Getting started

This page takes you through one shoot: bring photos in, cull them, caption the keepers and send them out. It assumes Photo Workroom is [installed](../README.md#download) and licensed.

## 1. Bring photos in

You can ingest from a card, or open a folder that already holds photos.

### Ingest from a card

![The Ingest window](images/ingest.png)

1. Insert the card and choose **File > Ingest**.
2. In **Disks**, tick the card. The count beside it is the number of photos Photo Workroom found on it.
3. Under **Destination Folder Roots**, choose **Primary Destination** and pick the folder the photos should land in. To write a second copy to another drive, tick **Secondary** and choose a second folder.
4. Under **Copy Photos**, choose how to name the destination folder. **Into dated folder with name** makes a folder named for the day you ingest, followed by the name you type.
5. To rename files as they copy, type a template in **Rename Ingested photos as**, such as `Job_{seqn}`. **Variables** lists everything you can use in a template.
6. To write your caption fields into every copy, tick **Apply Metadata Template to photos**.
7. Choose **Ingest**.

Each copy is checked against the original. Ingesting the same card again copies only the photos it has not copied before. The ingest runs as a chore, so you can keep working while it copies.

**Erase Source Disk(s) after Ingest** is off by default. Turn it on only after you trust the destination, because an erase cannot be undone.

### Open a folder

Choose **File > Open Contact Sheet** and pick the folder. The contact sheet fills with one cell per photo. Nothing is imported or copied.

## 2. Cull

Select a photo and mark it. A photo carries three marks, and they do not affect one another.

| Mark | How |
| --- | --- |
| Tag | Press `T`. Press `T` again to remove it. |
| Star rating, 1 to 5 | Click a star under the thumbnail, or choose **Photo > Set Rating**. |
| Color class, 1 to 8 | Press a digit from `1` to `8`, or choose **Photo > Set Color Class**. Press `0` to clear it. |

Marks go to every selected photo. With nothing selected, they go to the photo under the pointer. Shift-click selects a run of photos. Control-click (Command-click on a Mac) adds or removes one photo. **Edit > Undo** reverses the last marking.

To check focus, select a photo and choose **View > Preview**. Preview shows the photo large, with a filmstrip of the folder beside it and a control panel that holds the histogram and the EXIF data.

![Preview with the filmstrip](images/preview.png)

When you have tagged your keepers, choose **View > Show Tagged** to hide everything else. **View > Show All** brings the rest back.

For a first pass, let Auto Cull do it. See [Auto Cull](features.md#auto-cull).

## 3. Caption

Select a photo and choose **Metadata > Metadata (IPTC) Info**, or press `I`.

![IPTC Info](images/iptc-info.png)

1. Fill in the fields you need, such as headline, caption, keywords and credit. The list on the left shows how many fields in each category are filled in. Choose **All Fields** to see the whole form.
2. To reuse a set of fields, choose **Presets** on the top bar and save them under a name.
3. Choose **Save & Next** to write the fields and move to the next photo.

Type a code between slashes to expand it. With `/fcc/` in your Code Replacements list, typing `/fcc/` in a caption gives the full team name. See [Code Replacements](features.md#code-replacements).

## 4. Send the photos out

Select the photos, then choose from the File menu:

- **Export** builds a web gallery, a text or XML list of metadata, or a Google Earth file.
- **Upload** and **FTP Photos as** send copies to an FTP or SFTP server, or to a Dropbox or Google Drive account. Box and PhotoShelter are not available in the Alpha. Set up the connection once under **File > Delivery Connections**.
- **Save As** writes resized copies as JPEG, TIFF, Photoshop PSD or WebP.

Each job runs as a chore. Choose **Window > Show Chore** to watch progress or stop one. If the app quits during a job, the next launch offers to recover the job or skip it.

## 5. Arrange the window

The contact sheet sits in the middle. Tool windows such as Favorites, Explorer and Chore sit around it. Drag a tool window by its icon or title row to move it. When the arrangement suits you, choose **Window > Layouts > Save Current Layout As** and give it a name. See [Darkroom](features.md#darkroom).

## Next

- [Feature overview](features.md)
- [FAQ and troubleshooting](faq.md)
- [Updates](updates.md)
