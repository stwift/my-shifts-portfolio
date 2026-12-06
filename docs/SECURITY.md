# Privacy and data handling

## Where the records live

The personal Android RC4 candidate stores schedules, pay rates, receipts, goals and notes in SQLite in the app's private directory. Android automatic backup is disabled. The browser stores records in its own IndexedDB. Access to the device or browser profile matters because the application retains the data there.

The Android system file picker lets the user choose where to export a backup. The JSON contains readable shift and financial records. Anyone receiving that file can read them. The app validates an import before replacing the active state and retains a single recovery snapshot for the last protected import. Undo restores that snapshot, including its earlier values.

## Account boundary

Cloud synchronization is disabled in the reviewed personal RC4 profile. In the separate Firebase test configuration, rules bind a personal snapshot to its authenticated owner and require a verified email. The local emulator suite exercised allowed owner access and denied access by a guest, an unverified user and a different account. A partial upload leaves the previous complete snapshot available.

## Release boundary

Advertising is off in the default personal build. A separate development variant exercised test ads. The acceptance record leaves real advertising consent, final production signing and store delivery open. The screenshots in this portfolio show a guest interface and test fixtures. Distribution of the application is separate from this portfolio.

[Platform-specific checks and open release items](QA.md)
