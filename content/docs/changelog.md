---
title: "Changelog"
subtitle: "What changed in each release."
group: "Reference"
weight: 120
---
## 0.8 (preview)

Server, web app, command-line client, Linux, Mac and Windows.

- **Security keys and passkeys** for the command-line client and the Windows app: confirm in your browser. Needs server 0.8.
- **Live updates recover** after sleep or a network change, instead of stopping until the app was restarted.
- **Command-line client:** now has its own repository and downloads, including Homebrew on the Mac (`brew install syncloom/tap/syncloom`). `syncloom daemon` uploads local changes within seconds.
- **Mac:** a Show in Finder button in the app window, which now opens the Syncloom folder.
- **Windows:** sign-in works on PCs without the Visual C++ runtime, the file list updates by itself, Explorer no longer keeps showing the syncing arrows, and there is a sync log.

## 0.7 (preview)

Server and web app.

- **Large downloads in Safari** are now streamed into Safari's own download list instead of being built inside the page (0.7.0).

## 0.6 (preview)

Server, web app, Linux client and Mac app.

- **Large downloads in Safari and Firefox** are collected on disk instead of in memory and need about twice the file size in free space while saving (0.6.1).
- **Download progress** in the web app, with cancel, and a live view of who is currently downloading your public links (0.6.1).
- **Windows preview:** first downloads for x64 and ARM64, with files on demand in Explorer. Tested on ARM64 only (0.6.2).
- **Faster downloads** in the web app, Finder, the Mac app and the Linux client, especially when the server is far away (0.6.2).
- **Shared with me in Finder:** a purple-tagged folder lists what others shared with you, in one folder per person. Read-only shares stay read-only. The person folders need server 0.6.
- An item moved out of a shared folder now disappears for the people it was shared with.
- A newly shared folder can be opened without restarting the app.

## 0.5 (preview)

Server, web app, Linux client and Mac app.

- **Invitations:** the admin page writes a ready-to-send message with a link that fills in the invite code.
- **Mac apps** you upload start again after a download: executable permissions and links are kept. In the web app a `.app` folder shows as one app and downloads as a zip. Apps uploaded earlier need uploading again.
- **Documents** such as RTFD, Pages, Numbers, Keynote and Xcode projects travel as one item. The Linux client receives them as a zip file.
- **Mac app:** "Remove Download" frees the space of a local copy.
- The apps show their installed version.

## 0.4 (preview)

Server, web app, Linux client and Mac app.

- **Passkeys** work for the second sign-in step, besides hardware security keys and authenticator apps.
- **Public links** show download progress and time left, and large files download faster.
- An interrupted upload continues instead of creating a second file.
- File names are unique within a folder, so every client shows the same names.
- On phones, one tap opens a folder; rename and move are in the menu.
- Mac app: Finder shows upload and download progress, items that were missing in Finder appear, and "Move to Trash" works.
- **0.4.1** (Mac app and Linux client): uploads are much faster, because several pieces are sent at once.
- **0.4.2** (server, web app, Linux client and Mac app): the Trash page opens quickly, emptying the Trash in Finder really deletes, and nothing new can be uploaded into a trashed folder.

## 0.3 (preview)

- **Mac app: automatic updates.** The app checks for new versions once a day and installs them after you confirm. "Check for Updates…" is in the menu bar menu. Updates are signed with a separate key and checked before they are installed. Version 0.2 has no updater, so install 0.3 once by hand.

## 0.2 (preview)

- Sharing is now **post-quantum hybrid**: the key of a shared folder is sealed with X25519 *and* ML-KEM-768, so recorded shares stay safe against a future quantum computer. Existing accounts upgrade automatically the next time a device unlocks the vault, and all earlier shares keep working. See [Encryption](/docs/encryption/#sharing).
- **Downloads:** a signed and notarized disk image for the Mac app (Apple silicon) and tarballs for Linux (x86_64 and arm64) are now on GitHub. See [Install](/install/#2-install-the-apps).
- The iOS, Android and Windows apps still have to be built from source, and need a rebuild with the new core before they send or receive hybrid shares.

## 0.1.3 (public preview)

- Docker images and Compose bundle: choose the published ports with `SYNCLOOM_HTTP_PORT`, `SYNCLOOM_HTTPS_PORT` and `SYNCLOOM_HTTP_BIND`; Compose pulls the images from Docker Hub; the encrypted files live in the `./files` folder
- Web: a long public link no longer breaks the Share dialog; downloads keep their name and extension in Safari and Firefox
- Mac app: whole folders can be dropped or uploaded, the storage meter stays current, and the app keeps running in the menu bar without its window
- Windows: the client now builds and runs on Windows 11 on ARM64

## 0.1.0 (public preview)

*The first public release. Expect rough edges.*

- End-to-end encrypted file sync and key/value storage
- Web app, macOS and iOS apps (Finder integration on macOS), Linux GTK app and CLI, Android app and a Windows client
- Mandatory two-step sign-in with any number of authenticator apps and hardware security keys, plus recovery codes
- Automatic three-way merge for text files, conflict copies, and "edit beats delete"
- Rename and move detection, versions, trash and configurable retention
- Sharing with people and password-protected public links with the key in the URL fragment
- OpenID Connect sign-in
- Live updates through a streaming change feed (web, macOS, iOS)
- Docker Compose bundle with automatic HTTPS and optional S3 storage

### Known limits

- The Windows client had not been built or tested yet at this release. It has since been tested on Windows 11 on ARM64 (see 0.1.3).
- The iOS Files extension and the Android app have not been tested on real devices.
- Security keys in the native apps work on macOS only so far. Other platforms use authenticator apps and recovery codes.
- Linux on-demand files (FUSE) and Windows Files On-Demand hydration are not implemented.
- The S3 storage backend has not been tested against a real S3 service.
- Revoking a share does not rotate keys yet.
