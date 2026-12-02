# ShiftCare Demo 0.21.3 beta

This Windows beta includes the accumulated changes since 0.21.1. Version 0.21.2 was a local,
unpublished iteration; its updated guide, fixes and security improvements are included in 0.21.3.

## Changes

- Updated the built-in guide with 16 practical sections, 18 troubleshooting topics, search and direct links. Fully available in Russian, English and Hebrew, with mobile layouts and RTL support.
- Implemented the framework for offline Ed25519 license certificates, activation codes and public keys pinned in the client, plus operator-issued invitations for organization owners. Retained support for trusted legacy licenses and strengthened protections against invalid license imports and reuse of revoked certificates. New commercial activation is not yet available in this beta build.
- Refined organization and department access checks for portal data, members, invitations, full synchronization and Excel/Word exports.
- Fixed calendar-week handling, limits on the number of preference days, concurrent submissions and administrator review decisions. Failed reloads no longer replace displayed data with an empty result.
- Improved consistency of concurrent schedule writes, ID and count handling, and Unicode export filenames. Added a bounded PostgreSQL connection pool for the cloud backend.
- Moved invitation, password recovery and email verification tokens from URL query strings to fragments and request bodies. Sanitized sensitive URL data in diagnostics and added shared limits for concurrent login and password-reset attempts.
- Compiled the Windows application's own backend and desktop launcher into native modules. Package checks reject protected Python source/bytecode, working databases and private files; the EXE self-test uses isolated temporary data.
- The packaged client's standard/Demo mode and license/update trust settings are now set at build time. User-controlled environment variables cannot enable developer mode, bypass licensing or replace trusted keys.
- Updated dependencies and Cloud Build IAM settings. Android development is deferred and is not included in this release; the local Android development files have been preserved.

## Installing the Windows beta

The 0.21.3 beta installers are **not Authenticode-signed**. Install them manually from the
Assets section of the corresponding standard or Demo release. Windows may display an unknown
publisher warning. The built-in updater continues to enforce signature and pinned-certificate
checks and rejects these unsigned installers.

These beta builds do not have a configured update signing certificate or public key for the
license issuer. **Automatic update installation and activation of new commercial offline
licenses are unavailable.**

Before updating manually, close the application and back up your local database. The installer
filenames are:

- Standard: `ShiftCare_Setup_0.21.3-beta.exe`
- Demo: `ShiftCare_Demo_Setup_0.21.3-beta.exe`

## Release scope and limitations

License verification runs offline. It does not confirm payment, renew subscriptions or check
revocation status online. Support for new commercial certificates requires a separate build
with a trusted issuer key configured.

Native compilation makes the code harder to reconstruct; reverse engineering remains possible.
HTML and JavaScript remain available for inspection.

Publishing Windows 0.21.3 does not deploy all accumulated features to the portal. The cloud
remains on the separately validated 0.21.1 version with a targeted security patch.

## Verification and checksums

The local 0.21.3 test run completed 350 tests: 302 passed and 48 PostgreSQL checks were skipped
because a test DSN was not configured. There were no failures. Both packaged EXEs passed their
self-tests and payload inspections. Each contains 82 native modules, with no protected Python
code in the checked PYZ archive or package files.

Installer checksums are included in the attached `SHA256SUMS.txt`.

GitHub CI passed for the release source commit on Windows with Python 3.13 and on Linux with
Python 3.12 and 3.13, including PostgreSQL tests in the Linux jobs.
