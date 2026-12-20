# Security Policy

## Supported Versions

Only the latest release of **Ozan Soundboard** receives bug fixes and security updates.

## Reporting a Vulnerability

If you discover a security vulnerability, APO/COM registration issue, or memory safety bug, please report it privately instead of opening a public issue:

1. Go to the **Security** tab of this repository.
2. Select **Advisories** → **Report a vulnerability** (GitHub Private Vulnerability Reporting).
3. Include a clear description of the issue, Windows version, and reproduction steps.

You can expect an initial acknowledgment within a few days.

## Scope & Privacy Guarantee

- **100% Offline:** **Ozan Soundboard** (`ozan.exe` and `ozan-apo.dll`) does not connect to the internet, collect user data, or transmit telemetry.
- **Audio & Input Handling:** `ozan-apo.dll` only mixes user-triggered local audio files into the active microphone stream via lock-free local shared memory and preserves existing manufacturer `FxProperties` APO chains. Global input hooks (`WH_KEYBOARD_LL`, `WH_MOUSE_LL`, Raw Input) are processed strictly in-memory for user-configured soundboard hotkeys and are never logged or transmitted.
- **Official Binaries:** Pre-compiled binaries and SHA-256 checksums are published exclusively on the [GitHub Releases](https://github.com/GeOfRi0/Ozan/releases) page.
