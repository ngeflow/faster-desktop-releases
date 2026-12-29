# Ngeshare Desktop — Releases

Public distribution point for **Ngeshare Desktop**, the desktop build of the Ngeshare learning platform (a Go app since 1.0.0; 0.16.x and older were Tauri).

> Source code lives in the private repo `ngeflow/faster-desktop`. This repo only hosts the download page and release binaries.

## Download

Landing page: https://ngeflow.github.io/faster-desktop-releases/

Direct links to the current release (1.0.2):

- macOS (Apple Silicon): https://ngeflow.github.io/faster-desktop-releases/downloads/1.0.2/Ngeshare-Desktop-1.0.2-aarch64.dmg
- Windows (x64): https://ngeflow.github.io/faster-desktop-releases/downloads/1.0.2/Ngeshare-Desktop-1.0.2-x64-setup.exe
- Linux (amd64 .deb): https://ngeflow.github.io/faster-desktop-releases/downloads/1.0.2/Ngeshare-Desktop-1.0.2-amd64.deb

From 1.0.0 the app updates itself (signed updates from the `mygo-v*` GitHub releases here). Installs of 0.16.x cannot update into it: install the current version once by hand.

## Docs

- [Hangout Online — Web-Based Version with a Local Server](https://ngeflow.github.io/faster-desktop-releases/hangout-online-web-based-explainer.html): why we test Hangout Online in the browser first, and how that gives confidence in the desktop app.

## Install

### macOS (Apple Silicon)

1. Download the `.dmg`, open it, drag **Ngeshare Desktop** to Applications.
2. The app isn't signed/notarized yet, so Gatekeeper will block the first launch. Either:   - Right-click the app → **Open** → confirm, or
   - Strip the quarantine flag: `xattr -cr "/Applications/Ngeshare Desktop.app"`

### Windows (x64)

1. Download the `.exe`, run it.
2. Windows SmartScreen may show an "unrecognized app" prompt — click **More info** → **Run anyway** (the app is currently unsigned).

## System requirements

- **macOS**: 11 Big Sur or later, Apple Silicon (M1/M2/M3/M4).
- **Windows**: 10 or later, 64-bit.

## Releases

See [all releases](https://github.com/ngeflow/faster-desktop-releases/releases) for older versions and changelogs.
