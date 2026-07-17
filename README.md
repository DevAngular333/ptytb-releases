# PTYTB Releases

Public download repository for PTYTB Desktop.

The application source code is private and is not published here. This repository contains only release binaries and release metadata.

## Download

Open the release page:

```text
https://github.com/DevAngular333/ptytb-releases/releases
```

Download the newest PTYTB installer from the release assets.

## Current Beta

The first public test build is:

```text
PTYTB-Setup-1.0.2026-beta.1.exe
```

This beta is unsigned. Windows SmartScreen can show an Unknown Publisher warning. That warning is expected for the beta build and does not mean the installer hash check should be skipped.

## Verify SHA-256

Download `SHA256SUMS.txt` from the same release, then run:

```powershell
Get-FileHash .\PTYTB-Setup-1.0.2026-beta.1.exe -Algorithm SHA256
```

The hash printed by PowerShell must match the installer line in `SHA256SUMS.txt`.

## What Should Not Be Here

This repository must not contain:

- PTYTB source code.
- API tokens or GitHub tokens.
- Certificates or private keys.
- Browser cookies, profiles or signed URLs.
- Codex, ProxyPal or AI provider credentials.
- `latest.yml` for unsigned beta releases.

Stable signed releases can include `latest.yml` so the desktop updater can install them automatically.
