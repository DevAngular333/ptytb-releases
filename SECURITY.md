# Security Policy

## Reporting

Do not open public issues containing secrets, tokens, certificates, cookies, browser profiles or signed URLs.

Send a private report to the repository owner and include:

- Release tag.
- Installer file name.
- SHA-256 hash.
- Windows version.
- Clear reproduction steps.

## Beta Installer Trust

PTYTB beta builds are unsigned. Windows may show an Unknown Publisher or SmartScreen warning.

Before installing a beta build, verify the installer hash against `SHA256SUMS.txt` from the same GitHub Release.

## Stable Installer Trust

Stable releases should be Authenticode signed. For stable releases, verify:

```powershell
Get-AuthenticodeSignature .\PTYTB-Setup-1.0.2026.exe
```

The expected status for a stable release is `Valid`.
