# 5. Prove: keep the proof

Each case keeps the figures it was opened with and every decision made on it, so an auditor can follow it end to end.

## GAL-5.1 Evidence timeline

1. Every case MUST keep an ordered, immutable timeline of: the failing and passing runs attached to it, state changes, snoozes and closing decisions, each with its time and actor.
2. Entries MUST NOT be edited or deleted.

| Case C-308 · USD/2 · Mar 12 | |
|---|---|
| 06:00 | First failure: parity off by 7.50 |
| 06:40 | Owned by `ops@bank.example` |
| 08:00 | Snoozed until the bank file arrives |
| 09:00 | Fresh run: still off by 7.50 |
| 09:25 | Closed: correction posted as tx 6120 |

## GAL-5.2 Three ways to close

A case MUST close by exactly one of:

1. **Resolved by the next run.** A later run passes, and the case closes itself.
2. **Corrected.** A correcting transaction is posted in the ledger, and the case records its identifier while keeping its own.
3. **Accepted.** An authorized person accepts the difference, with a written reason.

Each path MUST be recorded with its time and actor.

## GAL-5.3 Stated read times

Every run MUST record the moment at which it read each source, including the safety margin applied (GAL-3.1).

## GAL-5.4 Evidence that stays

Editing a control MUST NOT change what past runs found. Every run and case MUST reference the control version it was evaluated against.

## GAL-5.5 Exact comparisons

All figures MUST be compared as exact integers in the smallest unit of their asset. Floating-point arithmetic MUST NOT be used to decide pass or fail.

| Figures as checked | USD |
|---|---|
| `@control:wallets` | 8,400.00 |
| Σ sub-accounts | 8,392.50 |
| Difference | −7.50 |
| Tolerance | 0.00 |
