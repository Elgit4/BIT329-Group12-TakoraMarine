# Individual WIP Policy and Observation Log

**Workflow owner:** @Elgit4  
**Work mode:** single-contributor Kanban  
**Observation requirement:** at least one complete week of genuine card movement

## Workflow states and WIP limits

| State | Limit | Entry rule | Exit rule |
|---|---:|---|---|
| Backlog | No limit | Recorded idea or accepted scope item | Acceptance criteria and estimate are clear; dependencies are understood |
| Ready | 3 | Story is refined, estimated and small enough to start | Pull one item only when In Progress is empty |
| In Progress | **1** | One story is actively being implemented | Implementation and developer checks are complete |
| Review / Test | **1** | Work is awaiting acceptance-criteria, responsive and regression checks | All checks pass, or the card returns to In Progress with a recorded defect |
| Done | No limit | No unfinished acceptance criterion remains | Closed only after the Definition of Done is met |

The main active-work limit is one. A single contributor should not start a second story while another is in progress. Review/Test is separate from implementation to make verification visible, even though the same contributor performs the check. This is a self-review step, not an independent peer review.

## Solo pull policy

1. Refine a story before moving it from Backlog to Ready.
2. Keep no more than three stories in Ready.
3. Pull exactly one story into In Progress.
4. Finish or explicitly unblock that story before pulling another.
5. Move completed implementation to Review/Test and run the acceptance checks.
6. If a check fails, return the card to In Progress and record the defect.
7. Move a story to Done only when the acceptance criteria and Definition of Done pass.
8. Record the date/time of every state change. Do not estimate timestamps later from memory.

## Current repository snapshot — 21 December 2026

The 12 active issues (#2–#6 and #8–#14) are assigned to @Elgit4. At inspection, they remained open and in Backlog; no issue had a verified Ready, In Progress, Review/Test or Done timestamp in the available repository record. Assignment records ownership only. It does not establish that work started.

This is a baseline snapshot, not evidence of a completed one-week observation.

## One-week observation record

| Checkpoint | Actual date/time | Backlog | Ready | In Progress | Review/Test | Done | Card movements / source |
|---|---|---:|---:|---:|---:|---:|---|
| Baseline | Not yet evidenced | 12 | 0 | 0 | 0 | 0 | All 12 active issues were in Backlog at initial inspection |
| Day 1 | Pending actual observation | — | — | — | — | — | — |
| Day 2 | Pending actual observation | — | — | — | — | — | — |
| Day 3 | Pending actual observation | — | — | — | — | — | — |
| Day 4 | Pending actual observation | — | — | — | — | — | — |
| Day 5 | Pending actual observation | — | — | — | — | — | — |
| End of week | Pending actual observation | — | — | — | — | — | — |

Do not turn the pending rows into historical events. The assignment deadline stated in the brief was 14 December 2026 at 7:00 PM; the repository evidence pack was created on 21 December 2026. A prospective week can only satisfy a late/resubmission requirement if the lecturer accepts that arrangement.

## Required screenshots

Capture genuine screenshots from the GitHub Project board at the baseline, at meaningful mid-week checkpoints, and at the end of the week. Each screenshot must show as much of the following as possible:

- Project title and workflow columns.
- Cards with issue numbers and titles.
- The visible WIP limits or the board's documented WIP policy.
- Capture date/time.
- Student identity: **BC/ITN/24/120** and **@Elgit4**.

Keep the original images. Any crop or identity annotation must not conceal the board title, columns, cards or timestamps. Do not submit a locally drawn board or markdown table as though it were a GitHub screenshot.

## Bottleneck trigger

If Ready is empty while Backlog contains refined stories, the constraint is backlog-to-ready preparation. If In Progress stays full while Review/Test is empty, implementation is the constraint. If Review/Test accumulates work, verification is the constraint. Use the observed queue and waiting time to identify the bottleneck; do not guess based on role titles.