# My Shifts

[Русская версия](README.ru.md) · [Open the guest web demo](https://myshifts.stwiftapps.com/)

My Shifts is a personal shift calendar that tracks earnings, payments and savings goals. It helps a shift worker decide whether a payslip matches the hours worked and how much of the expected pay has actually arrived.

| Guest calendar | Earnings summary |
| --- | --- |
| ![English web calendar with a two-on, two-off schedule](assets/screenshots/guest-calendar.png) | ![English web summary showing a 1,680 dollar forecast and zero received](assets/screenshots/guest-summary.png) |

In this web 1.2.0 example, a two-on, two-off rota produces 14 twelve-hour shifts. At $10 an hour, 168 planned hours yield a $1,680 forecast. With no confirmed work or receipts entered, actual earnings and payments remain $0. [Try a one-week version](assets/demo/guest-walkthrough.md)

## Product capabilities

- Build repeating day, night or custom cycles. Apply a new rota from a chosen date, account for unpaid breaks and make a one-day exception.
- Compare planned and actual work. Track hourly, per-shift or monthly pay, advances and KPI amounts. Balances stay separate by currency.
- Record savings goals, contributions and withdrawals. An opening balance carries into the history without becoming a new deposit.
- Start as a guest. The personal Android candidate keeps the calendar and calculations available offline. The UI supports English, Russian, Uzbek, Kazakh and Turkish.

## How the app saves a shift

![Shared schedule and pay model, local Android and browser storage, and a separately tested cloud integration](assets/diagrams/architecture.svg)

The **JavaScript, HTML and CSS** client writes through a revision-checked repository. **Java, Android WebView and SQLite** provide the Android host and local storage. The browser uses **IndexedDB**. A protected import saves the previous state so the user can undo it. A change to the schedule leaves confirmed work and receipts intact.

A separate **Firebase Authentication and Cloud Firestore** path was exercised with two emulator clients. Independent edits merge, and competing edits to the same record are reported for resolution. The personal RC4 release profile disables accounts and cloud synchronization. [Architecture](docs/ARCHITECTURE.md) · [Privacy and data handling](docs/SECURITY.md)

## QA and release status

| Scope | Result |
| --- | --- |
| Public web demo | Version **1.2.0** observed on 6 December 2026. A fresh guest session created the example above and retained the forecast after reload. |
| Android development candidate | **1.2.1-rc4-dev**, build 22. On Android API 37, two RC3-to-RC4 upgrade paths preserved the checked records. A saved 10 h 5 min shift reopened after a cold start offline. |
| Release checks | The recorded RC4 release suite passed 113 Node tests. The Android UI matrix passed 41 configurations on API 37. A focused rerun of 40 model and merge tests passed on 6 December. |
| Android distribution | Public release on hold. An API 34/WebView 113 configuration repeatedly failed to open the calendar. The API 37 audit also documented low clock contrast on the native recovery screen. Physical-device and Play delivery checks remain open. |

[Test results and limits](docs/QA.md) · [Android upgrade case and screenshots](docs/CASE-STUDY.md)

## My role

I initiated and own My Shifts. I defined the user journeys, set priorities and acceptance criteria, investigated discrepancies and decided when to hold a release. ChatGPT, Codex and other AI agents assisted me with technical research, coding and refactoring, test automation and documentation. The upgrade case shows the evidence I used to make a release decision. [Product decisions](docs/PRODUCT.md)
