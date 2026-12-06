# Quality assurance

The Android acceptance unit is a particular build, WebView provider and device configuration. The browser demo and the optional cloud integration have separate evidence.

| Check | Result | What it establishes |
| --- | --- | --- |
| Focused model rerun, 6 December 2026 | 40 of 40 Node tests passed | Existing tests covered shift timing, period boundaries, pay and KPI, savings history and synchronization merges. Some savings tests exercise historical reward logic, which is disabled in the personal release. |
| Recorded RC4 release suite | 113 of 113 Node tests passed, seven DOM groups passed, 20 of 20 artifact-verifier tests passed | Checked domain logic, rendered DOM behavior and packaging regressions. A separate JVM regression exercised the Android renderer and file-picker handling. |
| Recorded synchronization suite | 7 of 7 protocol tests passed, plus the offline account DOM scenario | Checked record conflicts, deletion, retries and edits made during upload. |
| Firebase Auth and Firestore emulators | 7 of 7 tests passed | Covered a verified second client, guest-data transfer, rejected access by other users and stale writes. The target was a local emulator project. |
| RC3 → RC4, Android API 37 | Two upgrade paths preserved the checked records | Locally built and prepared development APKs. The offline restart and JSON export were exercised on both. |
| UI matrix, local Dev/test, API 37 | 41 of 41 configurations passed the defined checks | Navigation, calendar labels, saved duration and a large currency amount across language, theme, width and font-scale combinations. Five priority configurations also exercised saving and reopening. |

These rows include overlapping suites. The 40-test rerun draws from the same project and should be read on its own.

## Reproducing the status-bar observation

Open the two original PNGs at full size. Sample the solid white clock glyphs and the flat pixels immediately behind them in the upper left. The calendar background is `#111A16`. The recovery background is `#F7F8F4`. The white foreground is `#FFFFFF` in both. Relative luminance gives contrast ratios of approximately 17.749:1 and 1.067:1, respectively. These measurements describe the system clock. The message and retry control remained legible.

[Calendar image](../assets/screenshots/android-calendar.png) · [Recovery image](../assets/screenshots/android-recovery.png)

## Open acceptance items

- On Android API 34 with WebView 113.0.5672.136 the renderer stopped again after retry. The successful API 37 run used WebView 145.0.7632.218. The cause of the API 34 failure remained unresolved.
- The API 37 run observed TalkBack focus on the calendar and retry action. Audio output was disabled in the emulator. Spoken output and use on a physical handset still require acceptance.
- The production artifacts reviewed in the audit were unsigned. Final release metadata, a physical-device check and delivery through Google Play were pending. The RC4 decision was **no-go for public Android release**.

[Upgrade case and release decision](CASE-STUDY.md)
