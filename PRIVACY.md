# Photo Workroom Privacy Policy

**Effective 14 December 2026**

Publisher: Chris Carter Media, Louisville, Kentucky. Contact: contact+pw@chriscartermedia.com

This policy explains what Photo Workroom, our desktop app for Mac and Windows (the "Software"), and the services we run for it (the license server and the relay) collect, why, how long we keep it, and how to ask us to delete it. "We" and "us" mean Chris Carter Media. It is part of the Terms of Service and License Agreement (the "Agreement"), which is installed with the Software and published with this policy in `TERMS.md`. Section numbers below refer to the Agreement. If the two ever differ, tell us at the address above; we will fix both.

## The short version

- The Software has no advertising, no analytics or tracking software, and no cookies. It does not send us a list of what you open, and it does not read your photos except on your own computer.
- It contacts us only for license checks, the hardware survey (which asks you first), crash reports (sent automatically in alpha builds), and the relay if you use it. It contacts GitHub to check for updates.
- We do not sell your personal information and we do not share it for advertising.
- Your photos and metadata stay yours. They leave your computer only where you tell the Software to send them, or, in alpha builds, as fragments that can end up in a crash report (see "Crash reports").

## What we collect and why

### License key and activation

When you activate the Software, and from time to time afterwards, it sends your license key, a hashed identifier derived from your operating system's machine ID, and the label "Photo Workroom" to our license server at ftp.photoworkroom.com, and receives a signed answer. The server also sees your IP address and the time of each request. If you sign in with an email address and password instead of a key, those go only to the license server over HTTPS.

For each license, the server records the name of the person it was issued to, the key, its limits and status, and for each activated computer the hashed identifier, a label, when it was last seen, and the usual network details of the request. We use this to run licensing and to support you (Agreement sections 4.2 to 4.8).

### Hardware survey

If you agree, the Software sends a report about your computer. The first time you open each new version, in builds that include the survey (all alpha builds), it shows a dialog asking whether to send one. The dialog shows you the values first, nothing is sent unless you choose Send, and if you choose No Thanks nothing is sent for that version. It asks again for the next version, so it is asked once for each version, not once only.

The report contains the version of Photo Workroom, the hashed computer identifier, and these categories, in this order:

- Operating system: its name, version and build, whether it is 64-bit, whether it runs under emulation, and whether the computer is on battery or mains power and in a low-power mode;
- Processor: maker, model, speed, and the number of cores of each kind, including whether hyper-threading is on;
- Memory: the total and free amount, and its type where the system reports it;
- Graphics: each graphics card, its maker, model, memory and driver, whether it is built in or separate, which one draws the screen, and which video formats it can decode;
- Displays: how many, and the resolution, scale and refresh rate of each, including the main display;
- Storage: for the system disk, the disk the Software's cache is on, and disks that hold photos, the kind of drive, how it connects, total and free space, and file system type;
- USB and card readers: the USB controllers and the speed of attached storage and card readers;
- Network: the type of each connection (such as wired or Wi-Fi) and its link speed;
- Processor features: which instruction sets the processor supports, such as AVX2, AVX-512 and NEON.

The report does not contain your photos, file names, folder names, disk or volume names, the computer's name, or any network name, address or hardware address. It is sent over HTTPS to our relay server at ftp.photoworkroom.com, with your key as the credential. The server checks the key with the license server and then stores the report with the name on your license, so it is not anonymous. The server does not store your key in the report file. If sending fails, the Software tries again at a later launch. We use survey data to decide which computers to support and how to tune the Software.

### Crash reports

If the Software quits unexpectedly, it saves a crash report on your computer. In alpha builds, the next time you open the Software it sends the report to our relay server, after a one-time notice, whether or not you took the survey. There is no setting to turn this off in an alpha build. In beta and public builds the Software asks you first, once per version, and sends nothing if you decline.

A crash report contains:

- a crash dump: a snapshot of the program's state at the moment it failed, including which parts of the program were running, their call lists, processor registers, the list of loaded program modules, and pieces of the program's memory. Pieces of memory can include things you had open, such as file and folder names, metadata text, license information, or parts of a photo;
- the last part (up to 256 KiB) of the program's log file, which can include file and folder names and the actions the Software was taking;
- the program version, the build revision, the operating system family, and a random report number.

The report is sent with your key as the credential and is stored on our server in a folder named after the name on your license. A report that cannot be sent stays on your computer in the Software's cache folder, and you can delete it. We use crash reports only to find and fix faults.

### Update checks

By default once a day (or weekly, monthly or never, as you set in Settings, and whenever you choose Check for Updates), the Software asks the public Photo Workroom page on GitHub (github.com/ChrisCarter22/Photo-Workroom) for a small update list. GitHub receives your IP address and the request details, including the name and version of the program, and handles them under GitHub's own terms and privacy statement. We do not receive that information. If you choose Update, the Software downloads the changed files from GitHub and checks them against a signed update list before installing them. Nothing is downloaded or installed until you choose Update.

### Relay service (Host FTP)

If you use Host FTP in its default relay mode, photos pass through our relay at ftp.photoworkroom.com on the way to your computer. The relay stores:

- Files in transit. A file is held on the relay's disk, unencrypted, from the moment a camera finishes uploading it until your Software confirms it received it. Then the relay deletes the file and its record immediately. A file that is never collected, and an upload that is interrupted, are deleted after 72 hours by default. We do not open or look at photos in transit.
- Accounts. For each photographer login you create: the login name, a one-way hash of its password (not the password itself), the photographer name you entered, and a random token that identifies your installation of the Software. The relay does not link the token to your key, although the login names the Software suggests end in four characters taken from your key. These records stay until you delete the login in the Software or we remove it.
- On your computer. Received files wait in the Software's cache folder until each one is complete. A file still waiting there after 72 hours is moved to the Trash (the Recycle Bin on Windows).
- Logs. The log records logins, failed logins and bans, uploads, deliveries, expired files and API calls, with times, login names, IP addresses, file names and paths, and sizes. It does not record file contents. The log rolls over at about 10 MB and keeps one earlier file, so older entries are discarded once about 20 MB has built up.

The camera-facing FTP connection is not encrypted, so a login, password or photo can be seen by anyone who can watch the network between the camera and the relay. The connection from the relay to your Software uses HTTPS. In Custom networking mode your own computer runs the FTP server and we do not see that traffic (Agreement section 9).

### Things you start

The Software contacts other parties only when you use these features. Uploads and email go straight from your computer to the destination you set up: an FTP or SFTP server, a Dropbox or Google Drive account, or a mail server. They do not pass through us, and your use of those services is under their own terms and privacy practices. For Dropbox and Google Drive you sign in on the service's own page in your web browser; the Software never sees that password. It receives a sign-in token for the account, which is kept in your operating system's secure credential store. For Dropbox, it also asks Dropbox for your account details when you sign in, and Dropbox sends back the account's profile, including your name and email address. The Software keeps only the email address, or your display name if there is no email address, to label the connection so you can see which account it uses. That label is kept on your computer, with the connection's settings and with the sign-in token. When you open the folder picker for Dropbox, the Software asks for the account details again, and uses them only to show the team's name if the account is in a team space. For Google Drive, it does not ask for your name, email address or any other account details. None of this is sent to us. On a Mac, map and place lookups use the services built into macOS; on Windows, map tiles come from OpenFreeMap, which learns your IP address and which map areas you view. Fetching a team roster requests a public web page from that team's or league's website. Voice-memo transcripts, where offered, are made by your operating system's own speech recognition; on a Mac this runs on the Mac itself when it supports that, and otherwise follows Apple's speech recognition terms. Syncing a camera's clock talks only to the camera (Agreement section 8.7).

### Google Drive

If you connect a Google Drive account, the Software asks Google for one permission: to see, create, change and delete the files and folders in your Google Drive (the `https://www.googleapis.com/auth/drive` scope). It needs this to show you the folders already in your Drive, so you can choose where your photos go, and to replace a file that is already there. Google does not offer a narrower permission that does both. The permission covers your whole Drive, but the Software uses it only as set out here.

- What it reads: the names of the folders in your Drive, and of your Drive itself, so it can show them when you pick a destination. In the folder you send to, it also reads the name, size and type of a file that has the same name as a photo you are sending, so it can replace that file instead of making a duplicate. It does not open or download the contents of any file in your Drive.
- What it writes: it uploads the photos you choose to send, replaces a file of the same name in the destination folder, and creates, renames or moves a folder to the Drive trash when you ask it to in the folder picker. It does not change or remove anything else.
- Where the data goes: between your computer and Google only. Folder and file listings, and the photos you upload, travel straight between the Software on your computer and Google. Listings are used only to show the folder picker and to carry out the upload; the destination you choose is saved with the connection's settings on your computer. Your Google sign-in token is kept in your operating system's secure credential store. We do not receive the token, your Google account details, or anything from your Drive, and none of it is stored on our servers.
- What we do not do: Google user data is not transferred to anyone else, not sold, not used for advertising, not used to build or train any model, and not read by any person.
- How to remove access: open your Google Account, go to the list of third-party apps with access, and remove Photo Workroom. The files already uploaded stay in your Drive until you delete them.

The Software's use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

### Kept on your computer only

Your photos, and the captions and other metadata written into them or into their sidecar files, stay where you keep them. The Software keeps its settings, library database, thumbnails and other caches, logs, and your license record in your user folders. Passwords and sign-in tokens for services you connect, and the relay's token, are kept in your operating system's secure credential store. We do not receive them. Uninstalling the Software does not delete these; they stay until you delete them.

## What we do not collect

- Your photos, and the contents of your files. The Software processes them on your computer. The exceptions are files you choose to send (delivery, relay), and fragments that may be inside an alpha crash report.
- Advertising identifiers, analytics, usage statistics, or a list of what you open.
- Cookies. The Software does not use them.
- Your computer's name, disk or volume names, or any network name, network address or hardware address in the hardware survey.

## How we use and share it

We use license data to run licensing and give support; survey data to decide which computers to support and how to tune the Software; crash reports to fix faults; relay data to run the relay. We do not sell it. We share it only with service providers who work for us and may not use it for their own purposes, and when the law requires it, to protect our rights or someone's safety, to investigate fraud, or in response to a lawful request. We keep it on computers we operate. If you use the Software outside the country where those computers are, your data is transferred to that country.

## How long we keep it

- License records: while your key is active and for 12 months after.
- Survey data and crash reports: up to 24 months from collection, and then deleted.
- Relay files, accounts and logs: as described under "Relay service" above.
- We may keep anything longer when the law requires it, and we keep aggregated data that no longer identifies you.

## Your choices and rights, and how to ask for deletion

You can ask us for a copy of the personal data we hold about you, to correct it, or to delete it, and you can withdraw consent where we rely on it. Write to contact+pw@chriscartermedia.com and put "Privacy" in the subject line. Some data, such as a license record, is needed for the Software to work, and we may need to keep some to meet legal duties. If you are in the European Economic Area, the United Kingdom or California, the rights your law gives you, including the right to complain to a regulator, also apply.

To stop the Software sending anything, uninstall it. Uninstalling does not delete what we already hold; to have that deleted, write to us as above. You can also decline the hardware survey each time it is offered, delete unsent crash reports from the Software's cache folder, and set update checks to never.

## Security and breaches

We use physical, electronic and procedural safeguards, including HTTPS for the Software's connections to our services and access limits on the server. No system is perfectly secure. If a breach affects your personal data, we will tell you as the law requires.

## Children

The Software is for adults and is not directed to children. We do not knowingly collect personal data from anyone under 18. If you think a child has given us personal data, contact us and we will delete it.

## Changes to this policy

We may change this policy, and will post the new version in the Software or with the update, and show it with a new effective date. Material changes to what we collect or how we use it will be shown to you and, where the law requires it, we will ask for your agreement before they take effect. Earlier versions are available on request.

## Governing law

This policy is governed by the laws of the Commonwealth of Kentucky and applicable United States federal law, as set out in section 20 of the Agreement. Nothing removes any right you have under mandatory law to bring a claim in your own country or to have your own consumer law apply.

## Contact

Chris Carter Media, Louisville, Kentucky, contact+pw@chriscartermedia.com. For privacy requests, put "Privacy" in the subject line.
