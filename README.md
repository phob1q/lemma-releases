# Lemur — Releases

This repository hosts the published installers and auto-update metadata for
**Lemur**, the modular study platform. It contains **built binaries only** — no
source code.

Each release includes:

- **Windows:** `Lemur-Setup-<version>.exe`
- **macOS (Apple Silicon):** `Lemur-<version>-arm64.dmg`
- Update metadata (`latest.yml`, `latest-mac.yml`) used by the in-app
  auto-updater.

## Installing

Download the latest installer from the [Releases](../../releases) page.

- **Windows:** run the `.exe`; if SmartScreen warns, choose **More info →
  Run anyway** (the build is currently unsigned).
- **macOS:** open the `.dmg`, drag **Lemur** to Applications. On first launch,
  **right-click → Open → Open** (the build is not yet notarized).

Once installed, Lemur checks here for updates and installs them automatically.
