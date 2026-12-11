# 0. Conventions

## 0.1 Keywords

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** and **MAY** in this specification are to be interpreted as described in RFC 2119 and RFC 8174 when, and only when, they appear in capitals.

## 0.2 Identifiers

Requirements are identified as `GAL-c.n`, where `c` is the chapter (1 Model, 2 Define, 3 Evaluate, 4 Act, 5 Prove) and `n` the requirement within it. Identifiers are stable and never reused.

## 0.3 Core terms

- **Control.** A declared statement of what must be true about one or more balances, with a tolerance.
- **Run.** One evaluation of a control at a stated moment, producing pass or fail per asset.
- **Period.** The window over which runs are grouped into one verdict.
- **Case.** The record opened when a control fails for an asset in a period. It carries the figures, owner and decisions until it closes.
- **Account group.** A set of ledger accounts selected by an address pattern, such as all customer wallets.
- **External balance.** A balance held outside the ledger, such as cash at a partner bank, supplied through the external balance contract (GAL-1.3).

Amounts in examples are shown in major units for readability. Comparisons are always made on exact integers (GAL-5.5).

## 0.4 Out of scope for this version

This version specifies behavior only. It does not define interfaces, storage, notification channels or user interfaces.
