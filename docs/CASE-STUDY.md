# Case study · keeping a shift through an Android upgrade

The acceptance question was whether a worker could install an update, go offline and still find the same shift and pay records. A clean launch could succeed even if an upgrade had emptied the database. The owner therefore required a comparison of the records across the installation boundary.

## How the release candidates evolved

| Version | Decision or finding |
| --- | --- |
| 1.0 series | The local calendar already supported schedule periods, pay records, savings goals and protected backup imports. |
| 1.1 to 1.2 | The project added Firebase account and synchronization work alongside the offline model. The public web demo identifies itself as 1.2.0. |
| 1.2.1 RC1–RC3 | The personal candidate narrowed its default feature set. Successive revisions strengthened currency-history validation, calendar labels at large font sizes and checks on the actual packaged Android resources. |
| 1.2.1 RC4 | The Android host gained a native retry screen for a stopped WebView renderer. Acceptance covered both upgrade preservation and what a user sees during recovery. |

## Two installations, three observations each

The 2 December 2026 audit used an Android API 37 emulator and WebView 145.0.7632.218. It exercised two separate RC3-to-RC4 paths, one built locally and one using prepared development packages. Each path used compatible signing. The audit compared records before installation, after installation and after the first RC4 launch.

Both paths preserved the checked data. On the locally built path, the application JSON and all metadata and pending-change rows matched, including four shifts, three payments and twenty queue entries. SQLite's integrity check passed at all three observations. A 10 h 5 min shift opened after a cold start offline, and the system-file-picker export matched the stored data in both development paths.

## A recovery screen exposed another defect

On API 37, stopping the renderer brought up the native retry screen. Selecting the retry action returned the user to the calendar and the saved shift. At 320 dp with a 200% font scale, Russian UI and dark theme, the Android clock changed from white on a dark background to white on a pale background. Its measured contrast dropped from **17.749:1** to **1.067:1**. The retry button remained readable.

| Calendar | Native retry screen |
| --- | --- |
| ![White clock on the dark Android status bar](../assets/screenshots/android-calendar.png) | ![White system clock has little contrast against the pale background above the retry screen](../assets/screenshots/android-recovery.png) |

An earlier API 34 run with WebView 113 had repeatedly failed to reach the calendar. The API 37 run exercised a different configuration. The release decision remained **hold**. The contrast issue became a regression criterion for the next candidate, and physical-device and Play delivery checks remained open.

[QA scope and results](QA.md)
