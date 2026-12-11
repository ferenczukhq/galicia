# 1. Model: what you hold, and what you owe

Galicia compares two views of the same money: what the institution **holds** (cash at banks and processors) and what it **owes** (customer balances in the ledger). The difference between them is the figure every control ultimately protects.

---

## GAL-1.1 Balances, not transactions

1. Galicia MUST compare balances: amounts of one asset, read as of a stated moment.
2. Galicia MUST NOT require transaction-level matching to evaluate any control.
3. Each comparison MUST be per asset. Balances in different assets MUST NOT be combined.

**Rationale.** Balance controls answer the question that matters first, whether customer money is covered, and they can run every hour. Transaction matching explains a difference after it is found.

## GAL-1.2 Built on Volhynia

1. Galicia MUST read ledger balances from Volhynia account groups, selected by address patterns (VOL-2.2).
2. Every ledger read MUST be a point-in-time read (VOL-3.3) at a moment stated by the run (GAL-5.3).
3. Controls that involve only ledger balances MUST need no other source.

## GAL-1.3 External balance contract

1. Balances held outside the ledger MUST be supplied through a published contract, so that any bank, processor or file feed can provide them.
2. Each external balance MUST carry: its source, its asset, its amount as an integer in the smallest unit, and the moment it is valid for.
3. An external balance that is older than a staleness limit declared on the control MUST make the run inconclusive, not pass.

**Rationale.** A stale bank figure that happens to match is worse than no figure. Declaring freshness makes missing data visible.

## Illustration

| What you hold | USD |
|---|---|
| Cash at partner banks | 2,480.00 |
| Change at 14:10 | −40.00 |

| What you owe | USD |
|---|---|
| Customer balances | 2,520.00 |

| Difference | |
|---|---|
| Held − owed | −40.00 |
| Tolerance | 0.00 |
| Result | Fail · case opened |

Hourly runs: balanced at 12:00, 13:00 and 14:00; short 40.00 at 15:00, 16:00 and 17:00. All figures are illustrative.
