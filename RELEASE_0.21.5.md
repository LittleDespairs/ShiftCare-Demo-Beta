# ShiftCare Demo 0.21.5

This Windows Demo release combines the local 0.21.4 rc1/rc2 changes since 0.21.3 beta. It is intended for feature walkthroughs with sample data and product limits, rather than production scheduling.

## Changes

- Generated and swapped shifts respect actual time intervals across midnight and week boundaries. Saved manual overlaps appear in the report.
- Saved shifts remain visible and exportable after a position assignment is removed. Historical rosters belong to the selected period and do not authorize new generated assignments.
- Excel/Word exports include vacation labels and summaries in Russian, English and Hebrew, exclude vacation from worked hours, and keep user-provided spreadsheet labels as literal text.
- The standard product's Windows/cloud account handling, stable identifier mapping and employee identity checks were strengthened. Editable display names do not grant employee access, and explicit administrator unlinking is retained.
- Password-reset, verification and invitation tokens are consumed atomically. Signed-license rollback and same-revision conflicts are rejected, and full issuer-generated activation codes use a shared bounded size limit.
- Calendar dates are normalized before writes; impossible dates and unsupported week windows return validation errors.
- Packaged native runtime checks, release preparation and version ordering were improved.

## Manual installation and product limits

`ShiftCare_Demo_Setup_0.21.5.exe` is **not Authenticode-signed** and must be installed manually from the release Assets. Windows may show an unknown publisher warning.

Demo disables cloud synchronization, backups, automatic update installation and commercial activation. The standard 0.21.5 build also has no configured updater certificate pin or license issuer public key, so its **automatic update installation and new commercial offline activation remain unavailable**. Existing cloud legacy entitlements and trials in the standard product remain supported.

Offline license checking in the standard product does not confirm payment, renew subscriptions or establish current online revocation status. Signature and trust verification remain enabled. Future commercial activation requires a separate build with approved public trust material.

Publishing Windows files and deploying the cloud backend are separate operations. Android is deferred. Payment checkout, an AI assistant and user-photo uploads are not implemented in this release.

## Verification and repository scope

This repository contains release metadata rather than current application source or operator keys. Prior commits and releases are preserved. Native compilation increases reverse-engineering effort; it does not prevent reverse engineering.

The final local 0.21.5 suite passed **441/441 tests with a real isolated PostgreSQL database**, with no failures or skips. An additional focused run passed **24/24**. Both standard and Demo executables passed isolated self-tests, each loading **82 native modules**.

Frontend verification passed **44/44 checks across five JavaScript test files**.

| Installer | Size, bytes | SHA-256 |
| --- | ---: | --- |
| `ShiftCare_Demo_Setup_0.21.5.exe` | 29,865,933 | `7039eb0792f7bea2232bf5f87c76f1678de68862ecbb5872e37859dd633d1886` |

The same checksum is included in `SHA256SUMS.txt`. These results apply to the exact 0.21.5 build; prior RC checksums and test runs do not replace that verification. Publication and cloud rollout are separate operations and are not established by this local validation record.

Clean-Windows installation, upgrade, native WebView and uninstall acceptance have not been performed. A complete SMTP and desktop/cloud end-to-end run for the standard product has not been performed.
