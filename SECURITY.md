# Security policy

## Reporting a vulnerability

Report it privately. Do not open a public issue.

1. Open the [Security tab](../../security) of this repository.
2. Choose **Report a vulnerability**.
3. Describe the problem, the version and platform you tested, and how to reproduce it.

If you cannot use that route, email [contact+pw@chriscartermedia.com](mailto:contact+pw@chriscartermedia.com) with the subject "Security". Send the same details. Do not open a public issue either way.

Do not include your license key, and do not test against computers or accounts you do not own.

## Supported versions

Only the latest release receives security fixes. Update first if you are not on it. See [Updates](docs/updates.md).

## Scope

In scope:

- The Mac and Windows installers.
- The app's update mechanism, including how it verifies downloads.
- The Host FTP server and Live Ingest.
- How the app stores your license and settings.

Out of scope: reports that need physical access to an unlocked computer, and problems in the operating system or in other software.

## Verifying a download

Download Photo Workroom only from this repository's [Releases](../../releases) page. The app's updater verifies each update before it installs it: the file size, its SHA-256 checksum, and the signature on the update list. See [Updates](docs/updates.md#what-happens-when-you-choose-update-now).
