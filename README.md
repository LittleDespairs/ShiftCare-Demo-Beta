# ShiftCare Demo for Windows

Current release: **0.21.5** (`v0.21.5`), 2026-12-08.

- [Download the Windows installer](https://github.com/LittleDespairs/ShiftCare-Demo-Beta/releases/download/v0.21.5/ShiftCare_Demo_Setup_0.21.5.exe)
- [Release notes and SHA-256](https://github.com/LittleDespairs/ShiftCare-Demo-Beta/releases/tag/v0.21.5)
- [What changed in 0.21.5](RELEASE_0.21.5.md)
- [Normal and Demo downloads](https://download.shiftcare.co.il/)
- [Employee portal](https://portal.shiftcare.co.il/login)

This repository distributes Windows installers and release metadata. Current application source code is maintained in a private repository and is not included in this release snapshot. Historical commits and releases are preserved.

The 0.21.5 Demo installer is **not Authenticode-signed** and is installed manually. Windows may show an unknown publisher warning. The Demo is intended for feature walkthroughs, with sample data and product limits, rather than production scheduling.

Automatic update installation, cloud synchronization, backups and commercial activation are disabled in Demo. The standard 0.21.5 build also has no configured updater certificate pin or license issuer public key, so new commercial offline activation and automatic update installation remain unavailable there. Existing cloud legacy entitlements and trials in the standard product remain supported.

This release includes the scheduling, export, account and security fixes developed in the local 0.21.4 rc1/rc2 candidates. Publishing Windows installers and deploying the cloud backend are separate operations.

Android development is deferred and no Android package is included in this release.
