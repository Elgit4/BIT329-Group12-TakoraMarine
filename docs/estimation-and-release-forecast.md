# Estimation and Release Forecast

Project: Takoradi Marine & Safety Supplies  
Course: BIT329 Agile Methodologies  
Backlog source: [Refined team backlog](backlog.md)

## 1. Estimation method

Use relative story points (1, 2, 3, 5, 8) to represent the combined relative effort, complexity, uncertainty and testing needed—not hours.

### Planning-poker protocol

1. The Product Owner reads the story and acceptance criteria.
2. The team asks questions and agrees on the scope and Definition of Done.
3. Each estimator privately selects a point value.
4. All estimators reveal simultaneously.
5. The highest and lowest estimates explain their reasoning.
6. The team discusses differences and votes again until it reaches a shared estimate.
7. Record the final agreed value and any unresolved assumption.

**Evidence status:** The estimates in `backlog.md` are the current proposed baseline. Do not describe them as a completed team planning-poker vote until the team has actually run the session and recorded each member's vote. Complete the record below during that session.

| Story / issue | Isaac | Amoansah | Elvis | Jacob | Modzaka | Agreed points | Date / evidence |
|---|---:|---:|---:|---:|---:|---:|---|
| #2 Product data | To record | To record | To record | To record | To record | 2 proposed | To record |
| #3 Homepage | To record | To record | To record | To record | To record | 3 proposed | To record |
| #4 Catalogue grid | To record | To record | To record | To record | To record | 3 proposed | To record |
| #5 Product details | To record | To record | To record | To record | To record | 3 proposed | To record |
| #6 Search | To record | To record | To record | To record | To record | 2 proposed | To record |
| #8 Category filter | To record | To record | To record | To record | To record | 2 proposed | To record |
| #9 Sorting | To record | To record | To record | To record | To record | 2 proposed | To record |
| #10 Shortlist | To record | To record | To record | To record | To record | 3 proposed | To record |
| #11 Persistence | To record | To record | To record | To record | To record | 2 proposed | To record |
| #12 Reset / empty state | To record | To record | To record | To record | To record | 1 proposed | To record |
| #13 Responsive / accessibility | To record | To record | To record | To record | To record | 5 proposed | To record |
| #14 404 / metadata | To record | To record | To record | To record | To record | 2 proposed | To record |

## 2. Reasoning for the two largest estimates

The largest estimate is 5 points. The next estimate size used in this backlog is 3 points; several stories share it. The team should confirm these rationales during planning poker.

### Issue #13 — Responsive layout and accessibility (5 points)

This is the largest estimate because it spans several viewports and quality dimensions rather than one isolated interface element. It requires checking and potentially adjusting navigation, product cards, controls, text sizing, keyboard access, focus visibility, image alternative text and overflow at 375 px, 768 px and 1366 px. Changes to shared layout components can affect multiple pages, so regression testing is also needed. The estimate includes implementation, cross-device verification and correction of discovered defects. It assumes the catalogue pages already exist; a full redesign of unfinished pages would increase scope.

### Issue #10 — Product shortlist (3 points)

This estimate covers a connected customer workflow: adding products, removing products, showing an accurate count and presenting the selected items in a dedicated page or drawer. The interactions must remain consistent when the same product appears in the catalogue and detail view. Persistence after reload is deliberately separated into Issue #11, reducing overlap. The 3-point estimate assumes local in-memory state for the first increment and no account synchronisation or backend.

## 3. Backlog size and forecast basis

- Active stories: 12
- Total estimated backlog: 30 story points
- Sprint 1 planned scope: 11 points
- Sprint 2 planned scope: 19 points
- Forecast unit: one working week
- Velocity means story points accepted as Done per completed week. Started or partially completed stories do not count.

## 4. Release forecast

No completed sprint velocity has been measured yet. Therefore, the following is a **scenario forecast based on explicit planning assumptions**, not a claim about historical team performance.

| Scenario | Assumed velocity | Calculation | Forecast duration |
|---|---:|---:|---:|
| Best case | 12 points/week | 30 ÷ 12 = 2.5 weeks | 3 working weeks |
| Likely | 10 points/week | 30 ÷ 10 = 3.0 weeks | 3 working weeks |
| Worst case | 6 points/week | 30 ÷ 6 = 5.0 weeks | 5 working weeks |

### Forecast assumptions

1. The forecast covers the current 30-point backlog only; new scope is excluded.
2. A week means five working days with the five-person team available as planned.
3. Best case assumes strong availability, low rework and few blockers.
4. Likely assumes normal collaboration, ordinary review and testing effort, and some minor rework.
5. Worst case assumes reduced availability, review delays, integration problems or defects requiring rework.
6. A story counts toward velocity only when all acceptance criteria and the team's Definition of Done are satisfied.
7. The estimate assumes stories can be completed in increments and no external dependency blocks the whole release.
8. Forecasts are rounded up to whole working weeks because partial-week delivery cannot be guaranteed.
9. The forecast must be recalibrated after at least one completed week using actual Done points. Do not present assumed velocity as measured velocity.

### Reforecast record

| Review date | Completed week | Accepted Done points | Actual velocity | Remaining points | Updated likely duration |
|---|---:|---:|---:|---:|---|
| To record | 1 | To record | To calculate | To calculate | To calculate |
| To record | 2 | To record | To calculate | To calculate | To calculate |

