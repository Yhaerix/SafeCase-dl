# SafeCase

SafeCase is a local-first, offline desktop credential vault for organizing personal accounts and developer secrets in one secure place.

## Download

Get the latest Windows installer from the **[Releases](https://github.com/Yhaerix/SafeCase-releases/releases/latest)** page:
- **`SafeCase_x.y.z_x64-setup.exe`** — Recommended Windows installer (NSIS)
- **`SafeCase_x.y.z_x64_en-US.msi`** — Windows MSI package

> **Windows SmartScreen Note:** Early releases are not yet code-signed, so Windows may show a *"Windows protected your PC"* warning. Click **More info → Run anyway** to install.

## Security Highlights
- 100% offline — no cloud sync, telemetry, or outbound network requests
- Encrypted local vault (Argon2id + authenticated encryption in Rust)
- Auto-lock & automatic clipboard clearing
