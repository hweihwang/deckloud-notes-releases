# Deckloud Notes

Your notes from [Nextcloud Notes](https://apps.nextcloud.com/apps/notes) on Mac, Windows and Linux, straight from the Notes app your server already has. Nothing to install on the server, no relay, and your notes stay plain `.md` or `.txt` files. iPhone and iPad are waiting for Apple's review.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.png">
    <img src=".github/assets/hero-light.png" width="960" alt="Deckloud Notes on a Mac and an iPhone, showing a note with a checklist and the note list">
  </picture>
</p>

This repository holds the desktop downloads, update files, `SHA256SUMS.txt` and the public issue tracker. More at [deckloud.com/notes](https://deckloud.com/notes/).

## Download

| Platform | Status | Get it | Requirements |
| --- | --- | --- | --- |
| Mac (Apple Silicon) | Live (`v0.1.6`) | [macos-arm64-DeckloudNotes.dmg](https://github.com/hweihwang/deckloud-notes-releases/releases/latest/download/macos-arm64-DeckloudNotes.dmg) | macOS 14 or later on Apple Silicon. Signed and notarized. Intel Macs are not supported. |
| Mac (Homebrew) | Live (`v0.1.6`) | `brew install --cask hweihwang/nextcloud-deck/deckloud-notes` | macOS 14 or later on Apple Silicon |
| Windows | Live (`v0.1.6`) | [win-x64-DeckloudNotes-Setup.zip](https://github.com/hweihwang/deckloud-notes-releases/releases/latest/download/win-x64-DeckloudNotes-Setup.zip) | Windows 11 x64. Open the zip, then open Setup, no need to extract (unsigned, so SmartScreen may warn). A portable zip is in Releases. |
| Windows (winget) | Waiting for review | `winget install Deckloud.Notes` once [microsoft/winget-pkgs#507914](https://github.com/microsoft/winget-pkgs/pull/507914) is merged | Windows 11 x64 |
| Linux (Flatpak) | Live (`v0.1.5`) | `flatpak install https://deckloud.com/flatpak/com.deckloud.Notes.flatpakref` | x86_64 and arm64. Updates with `flatpak update`. |
| Linux x64 and arm64 | Live (`v0.1.6`) | [x64 Setup.tar.gz](https://github.com/hweihwang/deckloud-notes-releases/releases/latest/download/linux-x64-DeckloudNotes-Setup.tar.gz) · [arm64 Setup.tar.gz](https://github.com/hweihwang/deckloud-notes-releases/releases/latest/download/linux-arm64-DeckloudNotes-Setup.tar.gz) | Tested on Ubuntu 24.04. Needs GTK 3, WebKitGTK 4.1 and an unlocked Secret Service provider such as GNOME Keyring. Plain `.tar.gz` archives are in Releases. |
| iPhone and iPad | `1.0.0` waiting for Apple's review | Coming soon | iOS or iPadOS 17.0 or later |
| Android | Closed testing waiting for Google Play's review | Coming soon | Android |

The desktop app updates itself on Mac, on Windows when installed with Setup, and on Linux when run from the installer's folder. Flatpak updates with `flatpak update`. Every release includes `SHA256SUMS.txt`.

## What it does

- **Straight to your Nextcloud:** signs in through Nextcloud Login Flow v2 in your browser (two-factor sign-in works) and keeps the sign-in in your system keychain. No server plugin and no Deckloud relay.
- **Every note shows where its text is:** `On this device`, `On your Nextcloud` with the time, `Waiting` while the note is open in the web editor, or `Two versions`.
- **Offline edits that never overwrite newer text:** edits save on your computer first and sync when you are back online. Saves send `If-Match`, so a note changed on the server is never silently replaced. Edits on different lines merge; edits on the same lines show both versions side by side, and you choose yours, the server's, both as two notes, or a combined draft.
- **Earlier versions and undo:** up to 20 earlier versions of each note stay on your computer for 30 days, deleted notes stay in Recently deleted for 30 days, and you can export one note or all of them as Markdown files.
- **Writing:** a Markdown editor with checklists you tick in place, folders from your Nextcloud Notes categories, favourites, search inside every note, and photos and files (attachments need Nextcloud Notes 4.12.3 or later).
- **On your computer:** a menu bar or system tray icon for a new note, a new checklist or one of your 5 latest notes (you can hide it in Settings), and keyboard shortcuts.

## Free, Pro and organizations

- **Free with one Nextcloud account:** reading, writing, offline sync, conflict merge, earlier versions, 30 days of Recently deleted, search, folders, photos and files, and Markdown export.
- **Pro** adds more Nextcloud accounts. One €19 payment (VAT included) unlocks Pro for Deckloud, Deckloud Calendar and Deckloud Notes together on up to two computers. Deckloud Pro or Deckloud Calendar Pro on the same computer carries over automatically, and Pro from Deckloud on iPhone, iPad or Android unlocks your computer with a one-time code.
- **Organizations:** if your organization has a Deckloud license for its Nextcloud server, Pro turns on for covered members. An offline license in your managed configuration or policy file also turns on Pro with no license check to Deckloud. See [deckloud.com/business](https://deckloud.com/business/).

## Privacy

Your notes, titles, folders, photos, files and server address go directly between your computer and your Nextcloud server. Deckloud never receives them. Release builds send anonymous crash and usage reports to PostHog that never include note text, titles, folders or server addresses; you can turn them off in **Settings > Privacy**, and your organization can turn them off on devices it manages. Details in section 4 of the [privacy policy](https://deckloud.com/privacy/#notes).

## Other Deckloud apps

- [Deckloud](https://deckloud.com) for Nextcloud Deck ([desktop releases](https://github.com/hweihwang/nextcloud-deck-desktop-releases))
- [Deckloud Calendar](https://deckloud.com/calendar/) for Nextcloud and CalDAV calendars and tasks ([desktop releases](https://github.com/hweihwang/deckloud-calendar-releases))
- [Homebrew tap](https://github.com/hweihwang/homebrew-nextcloud-deck) for all three Mac apps

## Source code and support

Deckloud Notes is closed source; this repository holds releases, checksums and issues. If you hit a sync edge case or bug on your Nextcloud setup, please [open an issue](https://github.com/hweihwang/deckloud-notes-releases/issues) or email [support@deckloud.com](mailto:support@deckloud.com).

Deckloud is an independent personal project by Hoang Pham and is not affiliated with Nextcloud GmbH.
