# 4. Act: every failure has an owner

A failing control opens a case that moves from detected, to owned, to closed, and is routed to the team responsible for it.

## GAL-4.1 Case lifecycle

1. A case MUST have exactly one of three states: **detected** (open), **owned** (acknowledged) or **closed** (resolved).
2. A case MUST be opened automatically by the first failing run for its control, asset and period, with the figures of that run.
3. Moving a case to owned MUST record who took it, and that person MUST be visible to everyone who can see the case.
4. A case MUST close only by one of the three recorded paths in GAL-5.2.

| Step | State | Meaning |
|---|---|---|
| 01 | Detected | A failing run opens a case with its figures. |
| 02 | Owned | Someone takes it, and everyone can see who. |
| 03 | Closed | It ends by one of three recorded paths. |

## GAL-4.2 Events

1. Every change of case state MUST emit an event, such as `case.opened`, `case.owned` and `case.closed`.
2. Events MUST be deliverable to external consumers (for example, by webhook) so that cases can be routed to existing queues and tools.

Example route: `case.opened` → webhook → consumer → queue `treasury`.

## GAL-4.3 Routing

1. Routing MUST follow the labels on each control (GAL-2.0).
2. Changing a control's labels MUST NOT reassign cases already open, unless an actor does so explicitly.

## GAL-4.4 Snooze

1. A case MAY be snoozed until a stated time or event, such as the arrival of a bank file.
2. Snoozing MUST only mute notifications. It MUST NOT change the case's state, and runs MUST continue to be evaluated and attached.
