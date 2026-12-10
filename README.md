# ShiftEqua Demo for Windows

ShiftEqua is the new name of this scheduling application.

Current release: **0.22.1** (`v0.22.1`), 2026-12-10 — manual preview.

- [Download the Windows installer](https://github.com/LittleDespairs/ShiftEqua-Demo-Beta/releases/download/v0.22.1/ShiftEqua_Demo_Setup_0.22.1.exe)
- [Release notes](https://github.com/LittleDespairs/ShiftEqua-Demo-Beta/releases/tag/v0.22.1)
- [SHA-256 checksums](https://github.com/LittleDespairs/ShiftEqua-Demo-Beta/releases/download/v0.22.1/SHA256SUMS.txt)
- [Previous release: 0.21.5](RELEASE_0.21.5.md)
- [Normal and Demo downloads](https://download.shiftcare.co.il/)
- [Employee portal](https://portal.shiftcare.co.il/login)

The new `shiftequa.co.il` domains are pending registry activation. Use the working download and portal links above during the transition.

The release also includes `ShiftCare_Demo_Setup_0.22.1.exe` as a compatibility filename for older clients. It contains the same installer as the canonical ShiftEqua download. Historical release notes and checksums remain unchanged.

This repository distributes Windows installers and release metadata. Current application source code is maintained in a private repository and is not included in this release snapshot. Historical commits and releases are preserved.

The 0.22.1 Demo installer is **not Authenticode-signed** and is installed manually. Windows may show an unknown publisher warning. The Demo is intended for feature walkthroughs, with sample data and product limits, rather than production scheduling.

Automatic update installation, cloud synchronization, backups and commercial activation are disabled in Demo. The standard 0.22.1 build also has no configured updater certificate pin or license issuer public key, so new commercial offline activation and automatic update installation remain unavailable there. Existing cloud legacy entitlements and trials in the standard product remain supported.

Version 0.22.0 introduces the ShiftEqua name while preserving existing data locations, license formats and update compatibility. Publishing Windows installers and deploying the cloud backend are separate operations.

Android development is deferred and no Android package is included in this release.
