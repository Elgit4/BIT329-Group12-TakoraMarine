# One-Page Flow Analysis — Individual Kanban

**Contributor:** Elvis Nyarko Boateng — BC/ITN/24/120 — @Elgit4  
**Evidence baseline:** repository inspection on 21 December 2026

## What the available data shows

The active backlog contains 12 open stories worth 30 proposed points. All 12 issues were in Backlog at the initial repository inspection. They have since been assigned to the single contributor, @Elgit4, but assignment is not a workflow transition. The available issue records do not show five completed items or the Ready, In Progress and Done timestamps required to calculate flow metrics.

Consequently, **average cycle time and average lead time are currently not calculable**. They must not be reported as zero: zero would imply measured durations of zero days, which is not what the evidence says. The cycle-time register is prepared to capture at least five real completed items using a consistent calendar-day definition.

## Current flow condition

The verified baseline is a queue of 12 stories in Backlog and no evidenced items beyond that state. This indicates that the immediate constraint is the **Backlog-to-Ready entry point**: work has not yet been shown to pass through refinement and into a pull-ready state. It is not possible to claim an implementation or review bottleneck because there are no measured cards or waiting times in those states.

The repository snapshot provides a starting condition only. It does not prove one week of WIP-limited operation, card movement or throughput.

## One process change

Use a strict single-item pull system: keep Ready at no more than three stories, limit In Progress to one, and limit Review/Test to one. Before starting a story, confirm that its acceptance criteria, estimate and dependencies are clear. Do not start another item until the current item has passed review/test or has been explicitly returned with a recorded defect.

## How the change will be evaluated

During an accepted observation week, capture the board at baseline, at daily checkpoints and at the end of the week. Record each state-change timestamp for at least five completed items. Calculate:

- **Cycle time** = Done timestamp − In Progress timestamp.
- **Lead time** = Done timestamp − original request / Backlog-created timestamp.
- **Ready wait (diagnostic)** = Ready timestamp − original request timestamp.

Use calendar days consistently. Report the arithmetic mean for cycle time and lead time, identify the column with the largest observed queue or waiting time, and compare WIP-limit compliance across the week. Retain the Ready timestamp as a diagnostic, but do not substitute it for the original request timestamp when calculating lead time. A proposed improvement target is to keep In Progress at or below one item and reduce the oldest Ready wait once a real baseline has been measured.

## Evidence limitation

The assignment brief states a deadline of 14 December 2026 at 7:00 PM, while the repository evidence pack was created on 21 December 2026. No genuine one-week observation or five completed work items can be established from the current records. The analysis above therefore identifies only the observable starting constraint and defines a measurable improvement; it does not invent flow performance results.