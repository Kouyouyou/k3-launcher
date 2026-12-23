# Security Policy

## Supported Versions

Only the latest public release receives security fixes and updates:

| Version | Supported |
| --- | --- |
| `1.0.x` (latest: `1.0.7`) | Yes |
| Older builds | No — please update in K3 Launcher or from [k3launcher.com/download](https://k3launcher.com/download) |

## Verifying Downloads

Only download K3 Launcher from official sources:
- Website: [https://k3launcher.com/download](https://k3launcher.com/download)
- Direct installer (`v1.0.7`): `https://k3launcher.com/dl/K3Launcher-Setup-1.0.7.exe`

Always verify the SHA-256 checksum in PowerShell before running an installer:

```powershell
(Get-FileHash "$env:USERPROFILE\Downloads\K3Launcher-Setup-1.0.7.exe" -Algorithm SHA256).Hash.ToLower()
```

Expected hash for `v1.0.7`:
```text
b1100620784e12be61c27de53e29680ea764f04408a4179544c676088ee882b6
```

## Reporting a Vulnerability

**Please do not report security vulnerabilities in public GitHub issues.**

Instead, contact the maintainer privately through our [Official Discord Server](https://discord.gg/UMWckf6YMG) and ask to speak privately with staff regarding a security report.

Please include:
- The K3 Launcher version and Windows version
- Clear steps to reproduce or a description of the impact
- Screenshots or logs **with all personal data redacted**

> **Never share `.ROBLOSECURITY` cookies, passwords, Discord tokens, private server codes, or license keys** — not even in private support messages. We will never ask for them.

## Security Practices

- Account sessions, credentials, and private server links are encrypted locally on Windows (DPAPI).
- K3 Launcher uses the official Roblox client without injecting code, reading game memory, or modifying client files.
- All release updates are checked with SHA-256 verification.
- See our [Privacy Policy](https://k3launcher.com/privacy) for full details.
