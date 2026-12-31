# Deckloud Notes

Deckloud Notes opens your Nextcloud Notes on Mac, Windows, and Linux. This repository has downloads and issues, not source code. The app is not open source.

| | |
| --- | --- |
| Mac (Apple Silicon) | [macos-arm64-DeckloudNotes.dmg](https://github.com/hweihwang/deckloud-notes-releases/releases/latest/download/macos-arm64-DeckloudNotes.dmg) |
| Windows x64 | [win-x64-DeckloudNotes-Setup.zip](https://github.com/hweihwang/deckloud-notes-releases/releases/latest/download/win-x64-DeckloudNotes-Setup.zip) |
| Linux x64 | [linux-x64-DeckloudNotes-Setup.tar.gz](https://github.com/hweihwang/deckloud-notes-releases/releases/latest/download/linux-x64-DeckloudNotes-Setup.tar.gz) |
| Linux ARM64 | [linux-arm64-DeckloudNotes-Setup.tar.gz](https://github.com/hweihwang/deckloud-notes-releases/releases/latest/download/linux-arm64-DeckloudNotes-Setup.tar.gz) |
| Windows (winget) | `winget install Deckloud.Notes` |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.png">
  <img src=".github/assets/hero-light.png" width="960" alt="Deckloud Notes on a computer">
</picture>

## Notes and privacy

Notes stay Markdown files on your Nextcloud, syncing directly with your computer. Enable Nextcloud Notes on your server (4.12.3+ for photos and files).

Write and search offline. Above each note, you see if it is only on this device or on your Nextcloud with the time. If the same lines change in two places, you see both and choose. The app keeps 20 earlier versions per note and deleted notes for 30 days.

Usage and error reports hold no notes or titles and can be turned off ([privacy](https://deckloud.com/privacy/)).

## Install

Mac (Apple Silicon, macOS 14+): open the disk image and drag to Applications. Signed and notarized. Or use Homebrew:

```sh
brew install --cask hweihwang/nextcloud-deck/deckloud-notes
```

Windows 11 x64: open the zip and run the Setup inside. It is unsigned, so on "Windows protected your PC", click "More info", then "Run anyway".

Linux (x64, ARM64; tested on Ubuntu 24.04) needs GTK 3, WebKitGTK 4.1, and an unlocked keyring. Flatpak:

```sh
flatpak install https://deckloud.com/flatpak/com.deckloud.Notes.flatpakref
```

Or run `uname -m`, unpack the `tar.gz` for your processor, and run the installer inside without `sudo`.

Every release includes `SHA256SUMS.txt`.

## Update

Updates automatically; turn it off in Settings. Homebrew and Flatpak update their own copies.

## Remove

Mac: drag to the Trash. Windows: Settings, Apps. Linux: run the uninstall file in the app's folder under `~/.local/share`, or:

```sh
flatpak uninstall com.deckloud.Notes
```

Notes stay on the server.

## Pricing

Free with one account. Bought inside the app (paid once, VAT included), [Pro](https://deckloud.com/pricing/) works on every computer with your Nextcloud and adds more accounts, notes as PDF, a shortcut for a new note from any app, and app lock with a passcode. It is €39 for one app, or €59 through 19 March 2027 and €79 after for all apps (Deckloud, Calendar, Notes, future apps) and up to 4 people at home.

## Problems

Open a public issue here or email support@deckloud.com.

Deckloud Notes is independent, not affiliated with Nextcloud GmbH.
