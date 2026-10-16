# Verification status — Goldberg 0.9.2

Goldberg 0.9.2 is still an unreleased development candidate. A passing build does not imply release acceptance.

## User-reported manual evidence

On 2026-10-16, the owner reported successfully installing Goldberg 0.9.2 on a Samsung Galaxy A55 using `adb install -r` and successfully authenticating through real Google Sign-In. **The owner performed this manual test; Codex did not perform physical-device testing.** No exact APK digest or device log accompanied the report.

| Google behavior | Verification status |
| --- | --- |
| Real Google authentication | User-reported manual PASS |
| Google avatar import | UNVERIFIED |
| Customized nickname preservation during synchronization | UNVERIFIED end to end; local policy tests pass |
| Authenticated application restart | UNVERIFIED |
| Account switching | UNVERIFIED |
| Provider sign-out | UNVERIFIED |

The installation report does not establish retention of every user-data field. A separately seeded emulator upgrade preserves the original tested history/draft/profile/badge records. Do not broaden either source of evidence beyond what it checks.

## Automated and emulator evidence

The recorded development candidate passes 70 JVM tests and 30 executed Android instrumentation tests. Host SQLite migration, historical backup, history paging, English/Czech localization and instruction/Wiki structure checks pass. Lint has zero errors and reported warnings; these are not claimed resolved. Screenshots on this Wiki are actual emulator captures with controlled test data.

The isolated emulator opens Google's real account-setup UI and cancellation returns safely to the local profile. It does not have a signed-in Google account, so it cannot independently confirm the remaining authenticated behaviors. Runtime tests of Claude, Gemini, Cursor and Copilot integration are not claimed.

Publication remains blocked until the remaining mandatory Google behavior and UI/network acceptance checks are satisfied. Codex must not interact with the owner's physical phone. The current work remains tracked in [Issue #7](https://github.com/stokonn/Goldberg/issues/7) and [release issue #17](https://github.com/stokonn/Goldberg/issues/17).

[Home](Home) · [Developer Guide](Developer-Guide) · [Settings](Settings-and-Customization)
