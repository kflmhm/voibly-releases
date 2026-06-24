# Voibly — Releases

Official release channel for **[Voibly](https://voibly.app)**, the macOS dictation app by [Panze Studio](https://github.com/PanzeStudio).

This repository hosts **only** the distributable build artifacts and the auto-update manifests. The application source code lives in a separate private repository.

## What's here

Each [GitHub Release](../../releases) for a version `vX.Y.Z` contains:

| Asset | Purpose |
| --- | --- |
| `Voibly.dmg` | Notarized installer for manual download |
| `Voibly-darwin-arm64-X.Y.Z.zip` | Build consumed by the in-app auto-updater |
| `latest-mac.yml` | `electron-updater` manifest (version, sha512, size) |

## Auto-updates

The app uses [`electron-updater`](https://www.electron.build/auto-update) pointed at this repo
(`owner: kflmhm`, `repo: voibly-releases`). On launch it reads `latest-mac.yml` from the
newest release, compares versions, and downloads the `.zip` if a newer build exists.

> The `.zip` asset name **must** match the `url` field inside `latest-mac.yml`, or the update will fail to download.

## Download

Grab the latest `Voibly.dmg` from the [**Releases**](../../releases/latest) page.

---

© Panze LLC. All rights reserved.
