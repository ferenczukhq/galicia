# Galicia

[![CI](https://github.com/ferenczukhq/galicia/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/ferenczukhq/galicia/actions/workflows/ci.yml?query=branch%3Amain+event%3Apush)

**An open-source reconciliation layer that keeps checking the ledger, specified before it is built.**

Customer money exists twice: as cash held at banks, and as balances in a ledger. Galicia checks, on a schedule, that the two keep agreeing, and says when they stop. This repository holds its design specification: four primitives, in the order a control lives.

| | |
|---|---|
| **Status** | Draft specification, version 0.1 (December 2026) |
| **Implementation** | Skeleton. A placeholder state machine runs on czuk-log, the platform's replicated log, exercised by integration tests in CI. No reconciliation functionality yet; product implementation will begin once Ferenczuk's U.S. practice is operating. |
| **Maintainer** | Ferenczuk LLC · [ferenczuk.com](https://ferenczuk.com/open-source/galicia/) · contact@ferenczuk.com |
| **Related** | [Volhynia](https://github.com/ferenczukhq/volhynia) (ledger) · [Dnipro](https://github.com/ferenczukhq/dnipro) (money movement) |

## Why it matters

When a bank-fintech arrangement fails, the first question is whether the money the institution holds covers what it owes its customers. In the 2024 collapse of Synapse Financial Technologies, that question took months to answer. A control that checks the answer every hour, and keeps the evidence of every check, turns a forensic exercise into a routine report.

## The specification

| | Primitive | What it covers | File |
|---|---|---|---|
| | Model | What Galicia compares, and where the figures come from | [spec/01-model.md](spec/01-model.md) |
| 01 | **Define** | Four kinds of control: ledger integrity, balance thresholds, source parity, external backing | [spec/02-define.md](spec/02-define.md) |
| 02 | **Evaluate** | Schedules, periods, cases per asset | [spec/03-evaluate.md](spec/03-evaluate.md) |
| 03 | **Act** | Cases that move from detected, to owned, to closed | [spec/04-act.md](spec/04-act.md) |
| 04 | **Prove** | Evidence, closing paths, stated read times, exact figures | [spec/05-prove.md](spec/05-prove.md) |

Start with [spec/00-conventions.md](spec/00-conventions.md). Definitions are collected in [GLOSSARY.md](GLOSSARY.md).

## Scope

Galicia compares **balances**. It does not match individual transactions against bank statement lines; transaction matching is a separate problem with different data and failure modes. Galicia reads balances from [Volhynia](https://github.com/ferenczukhq/volhynia) and from external sources through a published contract.

## Code

The Rust crate in this repository is a skeleton with no reconciliation functionality. It holds [`Skeleton`](src/lib.rs), a placeholder state machine that counts the commands it receives, and [integration tests](tests/czuk_log.rs) that run it on the in-memory reference implementation of [czuk-log](https://github.com/ferenczukhq/platform/tree/main/crates/czuk-log), the replicated log of the [Ferenczuk platform](https://github.com/ferenczukhq/platform). The platform is pinned to a specific commit in [`Cargo.toml`](Cargo.toml), so each platform update reaches Galicia as a deliberate change checked by CI.

Requires Rust 1.88 or later.

```sh
cargo test
```

Continuous integration checks formatting, Clippy lints, tests, documentation, the minimum supported Rust version and, with [cargo-deny](https://github.com/EmbarkStudios/cargo-deny), dependency licenses, security advisories and sources.

## Contributing

Comments are welcome as GitHub issues referencing the requirement identifier (for example, `GAL-2.4`). See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Apache License 2.0. See [LICENSE](LICENSE).
