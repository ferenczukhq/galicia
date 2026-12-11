# 3. Evaluate: checked on a clock

A schedule decides when a control runs. A period decides how its runs add up to one verdict.

## GAL-3.1 Schedule

1. A control MUST run on demand, on a fixed interval, or on a cron expression.
2. Each run MUST read every balance as of one stated moment, set a small margin before the run starts, so that postings still in flight do not blur the result. The default margin MUST be stated by the installation.
3. Every run MUST record the moment it read each source (GAL-5.3).

| Every hour | |
|---|---|
| Runs at | :02 UTC |
| Reads balances as of | :01:00 |
| Runs per day | 24 |

## GAL-3.2 Period

1. A control MUST declare a period: continuous, daily, weekly or monthly.
2. In a continuous period every run stands alone. In the others, runs in the same window MUST be grouped into one verdict.
3. A daily period MAY end at a declared cut-off, such as a partner bank's end of day, instead of midnight. The cut-off and its time zone MUST be stated.

## GAL-3.3 Many failures, one case

1. For a given control, asset and period, Galicia MUST open at most one case.
2. Further failing runs in the same period MUST be attached to the existing case as evidence, not open new cases.

| Parity · USD · Mar 12 | |
|---|---|
| Hourly runs | 24 |
| Failing runs | 9 |
| Cases opened | 1 |

## GAL-3.4 Assets resolve on their own

1. Each asset of a control MUST be evaluated and tracked independently.
2. A fix that brings one asset within tolerance MUST close only that asset's case.

| Independent cases | Status |
|---|---|
| USD/2 · Mar 12 | Resolved |
| BRL/2 · Mar 12 | Open |
| USD/2 · Mar 13 | Pass |
