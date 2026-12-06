# Product decisions

My Shifts helps an individual shift worker answer three questions through the month. When am I working? How much have I earned? How much has actually arrived? A shift can be rescheduled, a break can be unpaid, and a payment can arrive in a different month from the work it covers.

| Scenario | Product decision | Acceptance example |
| --- | --- | --- |
| A rotating schedule changes next month. | Give each schedule an effective period and a cycle anchor. Keep exceptions for individual dates. | Applying a new period preserves the earlier month's hours and rates. Editing one day leaves its template intact. |
| A shift crosses midnight. | Record start, finish and break terms. Display duration in hours and minutes. | A noon-to-midnight shift with a 100-minute unpaid break has 10 h 20 min of paid time. |
| The worker receives an advance. | Keep the pay forecast, actual accruals and receipts separate. An advance counts toward the salary due. | Entering a partial receipt changes the amount outstanding. Confirming an accrual alone creates no payment. |
| Pay arrives in more than one currency. | Keep balances and payment history by currency. Link each receipt to its earning period. | A USD payment can reduce the USD balance while leaving the UZS balance unchanged. |
| The worker starts tracking an existing savings goal. | Record an opening balance separately from deposits, adjustments and withdrawals. | Importing an existing balance preserves savings without adding an invented deposit to the history. |
| The calendar is needed without a network connection. | Save edits on the device before any optional network work. The personal Android candidate can open directly in local mode. | Reopen a saved shift after a cold offline start and compare an export with the stored records. |

## Scope and ownership

The product owner initiated My Shifts, specified the workflows, prioritized defects, set acceptance criteria and decided whether the release evidence was sufficient. ChatGPT, Codex and other AI agents assisted with implementation, refactoring, technical research, test automation and documentation. The QA case below follows an owner decision from requirement to release outcome.

[Android acceptance case](CASE-STUDY.md) · [Recorded results](QA.md)
