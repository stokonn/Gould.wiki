# Verification status — Goldberg 0.9.2

Goldberg 0.9.2 is still an unreleased development candidate. A passing build does not imply release acceptance.

## User-reported manual evidence

On 2026-10-16, the owner reported successfully installing Goldberg 0.9.2 on a Samsung Galaxy A55 using `adb install -r` and successfully authenticating through real Google Sign-In. **The owner performed this manual test; Codex did not perform physical-device testing.** No exact APK digest or device log accompanied the report.

| Google behavior | Verification status |
| --- | --- |
| Real Google authentication | User-reported manual PASS |
| Google display-name initialization | UNVERIFIED |
| Google avatar import | UNVERIFIED |
| Customized nickname preservation during synchronization | UNVERIFIED end to end; local policy tests pass |
| Authenticated application restart | UNVERIFIED |
| Account switching | UNVERIFIED |
| Provider sign-out | UNVERIFIED |

The installation report does not establish retention of every user-data field. A separately seeded emulator upgrade preserves the original tested history/draft/profile/badge records. Do not broaden either source of evidence beyond what it checks.

## Automated and emulator evidence

Fresh checks on 2026-10-17 pass 70 JVM tests and 31 executed Android instrumentation tests on an isolated emulator after the Home and avatar-decoder corrections. Host SQLite migration, historical backup, history paging, English/Czech localization and instruction/Wiki structure checks pass. Lint has zero errors and 57 warnings; these are not claimed resolved. Screenshots on this Wiki are actual emulator captures with controlled test data.

The isolated emulator opens Google's real account-setup UI and cancellation returns safely to the local profile. It does not have a signed-in Google account, so it cannot independently confirm the remaining authenticated behaviors. Runtime tests of Claude, Gemini, Cursor and Copilot integration are not claimed.

Publication remains blocked until the remaining mandatory Google behavior and UI/network acceptance checks are satisfied. Codex must not interact with the owner's physical phone. The current work remains tracked in [Issue #7](https://github.com/stokonn/Goldberg/issues/7) and [release issue #17](https://github.com/stokonn/Goldberg/issues/17).

[Home](Home) · [Developer Guide](Developer-Guide) · [Settings](Settings-and-Customization)

## Resumed UI checks

The Practice notes field was inspected with the keyboard open in English/light and Czech/dark. The focused field and essential practice controls remain visible without duplicated keyboard padding. Review, historical notes and recording-editor focus were also inspected. Home, Profile and Practice remain accessible at 360dp width and 130% font scale; secondary content may scroll where necessary. Original design mockups are unavailable, so visual comparison uses the written specification. Audible harpsichord playback and the complete combination of every screen/theme/font size are not claimed tested.

The permanent Project now uses a Board layout grouped by Status. The Project remains private and requires an authorized GitHub account; public repository Issues and this Wiki remain separate. Application tasks are not closed merely because implementation exists locally.

## Final resumed automated run

The avatar regression first failed with a genuine division-by-zero in bitmap sampling. Initializing the sample size fixed it; all 31 Android tests then passed, including small and bounded large PNG decoding. This does not establish successful authenticated Google image retrieval. Home now shows the latest recorded session when Free Practice has produced history without a recent repertoire piece.

Candidate metadata: com.opus.piano, 0.9.2, version code 9. Actual signing matches the trusted published 0.9.1 APK. Candidate SHA-256: `7470fe7b477678946040df452813fc47708489883543bb3ea57bb2148bab4e7f`. This is an unreleased debug candidate, not a release download. Application source remains uncommitted while mandatory Google behaviors remain unverified.
