# Deckloud Notes

Independent native app for [Nextcloud Notes](https://apps.nextcloud.com/apps/notes). It connects directly to the standard Notes app your Nextcloud server already runs, with no extra server plugin, and your notes stay plain `.md` or `.txt` files.

This repository holds desktop downloads, update files, `SHA256SUMS.txt`, and the public issue tracker.

## Status and downloads

| Platform | Status | Download | Requirements |
| --- | --- | --- | --- |
| Mac (Apple Silicon) | Live (`v0.0.1`) | [macos-arm64-DeckloudNotes.dmg](https://github.com/hweihwang/deckloud-notes-releases/releases/latest/download/macos-arm64-DeckloudNotes.dmg) | macOS 14 or later on Apple Silicon. Signed and notarized (~48 MB). Intel Macs are not supported. |
| Mac (Homebrew) | Live (`v0.0.1`) | `brew install --cask hweihwang/nextcloud-deck/deckloud-notes` | macOS 14 or later on Apple Silicon |
| iPhone and iPad | `1.0.0` waiting for Apple review | Coming soon | iOS or iPadOS 17.0 or later |
| Android | Closed testing build in progress | Coming soon | Android |
| Linux and Windows | Coming soon | Coming soon | Desktop builds planned next |

On macOS, Deckloud Notes updates itself automatically (or via **Deckloud Notes > Check for Updates**). Every release includes `SHA256SUMS.txt` for verifying downloads.

## What it does

- **Direct sync with your Nextcloud:** signs in via Nextcloud Login Flow v2 in your browser (supports 2FA, stores credentials in macOS Keychain). No extra server plugin and no Deckloud relay server.
- **Visible sync state on every note:** tells you clearly whether your text is `On this device`, confirmed `On your Nextcloud` with timestamp, `Waiting` when locked by the web editor (HTTP 423), or in `Two versions`.
- **Safe offline edits with `If-Match` ETags:** edits made offline save locally first and sync when online. Non-overlapping edits merge automatically by line; edits on the same lines open a side-by-side picker to keep yours, keep the server's, keep both as two notes, or combine them.
- **Local history and recovery:** keeps up to 20 earlier versions per note locally for 30 days, holds deleted notes in Recently Deleted for 30 days, and exports one note or all notes as Markdown files.
- **Writing and Mac shortcuts:** Markdown editor with in-place checklists, folders from Nextcloud Notes categories, favourites, live search, photo and file attachments (on Nextcloud Notes 4.12.3+, with automatic 2048 px photo resizing and a **Keep original photos** switch in Settings), a menu bar icon for quick notes and recent notes (can be hidden in Settings), and standard Mac keyboard shortcuts.

## Pricing and privacy

- **Free for 1 Nextcloud account** with reading, writing, offline sync, conflict merge, earlier versions, 30-day Recently Deleted, search, folders, attachments, and Markdown export.
- **Deckloud Pro** (one-time purchase on desktop) adds multiple Nextcloud accounts and unlocks Pro across Deckloud, Deckloud Calendar, and Deckloud Notes. Existing Deckloud Pro, Deckloud Calendar Pro, and Deckloud organization licenses carry over automatically. Under managed offline organization licenses on Mac, the app makes zero background billing requests to Deckloud.
- **Privacy:** your notes, titles, folders, photos, files, and server URL go directly between your Mac and your Nextcloud server. Release builds send anonymous usage and error reports to PostHog (never note content, titles, folders, photos, or server URLs), which you can switch off anytime in **Settings > Privacy** or via MDM.

## Other Deckloud apps

- [Deckloud](https://deckloud.com) for Nextcloud Deck ([desktop releases](https://github.com/hweihwang/nextcloud-deck-desktop-releases))
- [Deckloud Calendar](https://deckloud.com/calendar/) for Nextcloud Calendar, Tasks, and CalDAV ([desktop releases](https://github.com/hweihwang/deckloud-calendar-releases))
- [Homebrew tap](https://github.com/hweihwang/homebrew-nextcloud-deck) for installing all three Mac apps

## Source code and support

Deckloud Notes is closed source; this repository holds releases, checksums, and issues. If you hit a sync edge case or bug on your Nextcloud setup, please [open an issue](https://github.com/hweihwang/deckloud-notes-releases/issues) or email [support@deckloud.com](mailto:support@deckloud.com).

Deckloud is an independent personal project by Hoang Pham and is not affiliated with Nextcloud GmbH.
