# 2. Define: four kinds of control

Each control selects account groups, names what must be true, and sets a tolerance per asset. With no tolerance declared, the tolerance is zero.

## GAL-2.0 Common rules

1. Every control MUST declare: a kind (GAL-2.1 to GAL-2.4), the account groups or sources it reads, the assets it covers, a tolerance per asset, a schedule (GAL-3.1) and a period (GAL-3.2).
2. A tolerance MUST be an exact integer amount, or a ratio stated as an exact fraction. When no tolerance is declared, it MUST be zero.
3. Every control MUST carry labels used for routing cases (GAL-4.3).
4. Controls MUST be versioned. Editing a control MUST create a new version and MUST NOT change any past run or case (GAL-5.4).
5. Creating or editing a control MUST record its actor.

---

## GAL-2.1 Ledger integrity

**Statement.** The ledger agrees with itself: what customers hold and what is owed to them net to zero.

1. The control MUST sum the selected account groups, with signs taken from their normal sides, and pass when the result is within tolerance of zero.
2. It MUST read all groups as of the same moment.

| Integrity · USD | Amount |
|---|---|
| Customer assets | 1,920.00 |
| Customer obligations | −1,920.00 |
| Tolerance | 0.00 |
| **Result** | **Pass · nets to zero** |

---

## GAL-2.2 Balance thresholds

**Statement.** A balance stays inside declared bounds.

1. The control MUST accept a lower bound, an upper bound, or both, per asset.
2. It MUST pass when the balance, read at the stated moment, is within the bounds.
3. A missing bound MUST mean no limit on that side.

| `@settlement:network` · USD | Amount |
|---|---|
| Balance | 310.00 |
| Lower bound | 0.00 |
| Upper bound | none |
| **Result** | **Pass · within bounds** |

---

## GAL-2.3 Source parity

**Statement.** Two sources that should hold the same figure agree.

1. The control MUST compare two figures, each read from a ledger account group or an external balance.
2. It MUST pass when the absolute difference is within tolerance.
3. Typical uses include a control account against the sum of its sub-accounts, and a processor's reported total against the ledger.

| Control vs sub-accounts · USD | Amount |
|---|---|
| `@control:wallets` | 8,400.00 |
| Σ `customers:*:wallet` | 8,392.50 |
| Difference | −7.50 |
| **Result** | **Fail · a case is opened** |

---

## GAL-2.4 External backing

**Statement.** Cash held outside the ledger covers what the ledger says is owed.

1. The control MUST compare the sum of external balances (held) against the sum of selected ledger obligations (owed).
2. It MUST pass when held minus owed is greater than or equal to minus the tolerance.
3. Every run MUST report the coverage ratio, held divided by owed, computed exactly and displayed with stated rounding.
4. An external balance outside its freshness limit MUST make the run inconclusive (GAL-1.3).

| Backing · USD | Amount |
|---|---|
| Owed to customers | 52,000.00 |
| Held at partner banks | 52,600.00 |
| Coverage | 101.2% |
| **Result** | **Pass · fully backed** |
