# Architecture

![Calendar and financial model write through a local repository to Android SQLite or browser IndexedDB. A separate test path connects verified accounts to Firestore.](../assets/diagrams/architecture.svg)

## From a shift to a saved record

The HTML, CSS and JavaScript interface uses the same domain model for scheduling and pay calculations. Schedule templates describe day, night and rest patterns. Dated exceptions, confirmed work, receipts and savings events have separate records. A new rota can change future plans while preserving the work and payments already recorded.

The repository checks the expected revision before committing. In Android, a Java bridge writes application state, metadata and pending changes in a SQLite transaction. The browser uses an IndexedDB transaction. On import, validation precedes replacement and a recovery snapshot can be saved in the same transaction. This gives the user a way to undo an incorrect import.

## Android host

The Java host loads the packaged UI into Android WebView. It checks the active WebView provider at startup, routes backup files through the Android system file picker and handles renderer termination. If the renderer stops, a native screen offers a manual retry. Committed data survives that event in the tested configuration. An edit still in an open form can be lost.

## Account and synchronization design

The personal RC4 release profile disables accounts and cloud sync. An independently testable Firebase path uses email verification, explicit transfer of guest data and private account snapshots. The client writes snapshot chunks and conditionally advances the current revision. A retry of an acknowledged operation has the same visible result. A stale writer cannot replace the current revision.

The merge algorithm compares the common base with local and remote records. Edits to different shifts combine automatically. Two different edits to the same shift, including deletion versus modification, produce a conflict. The client retains both inputs for resolution. The goal ledger is treated as a unit so that an automatic merge cannot separate related balances and events.

[Emulator and device evidence](QA.md) · [Privacy and storage boundaries](SECURITY.md)
