# Refined Backlog, Estimates and Planning-Poker Record

Project: Takoradi Marine & Safety Supplies  
Repository: https://github.com/Elgit4/BIT329-Group12-TakoraMarine  
Active backlog baseline: 12 stories, 30 proposed story points.

> Estimate status: these values are carried forward from the existing GitHub issues and backlog document. They are **proposed estimates**, not yet verified as the outcome of a team planning-poker session. The team must vote, discuss outliers and confirm or revise each value.

| Issue | Story | Priority | Proposed points | Acceptance criteria summary |
|---|---|---:|---:|---|
| #2 | Prepare the 12 product catalogue data | Must | 2 | All 12 source products; exact codes, names, categories, prices and descriptions; structured local data; no invented facts. |
| #3 | Build the homepage | Must | 3 | Shop name; three featured products with name/image/price; catalogue link; mobile/desktop usability. |
| #4 | Build the product catalogue grid | Must | 3 | All 12 products; exact code/name/category/price/description; image alt text; responsive grid. |
| #5 | Build the product details page | Must | 3 | Correct detail route; full supplied fields and image; shortlist action; related items only from available catalogue. |
| #6 | Implement product search | Must | 2 | Search by name and code; case-insensitive matching; helpful no-match state. |
| #8 | Implement category filtering | Must | 2 | Show actual categories; filter; clear filter; compatible with search. |
| #9 | Implement product sorting | Must | 2 | Sort by name/price; ascending/descending; updates view; compatible with search/filter. |
| #10 | Implement product shortlist | Must | 3 | Add/remove; visible count; shortlist page or drawer; review selected products. |
| #11 | Save shortlist after page reload | Must | 2 | Persist product codes in local storage; restore after reload; accurate count; update on removal; safe empty state. |
| #12 | Filter reset and empty results state | Should | 1 | Reset search/category; restore full list; informative empty state and clear action; compatible controls. |
| #13 | Responsive layout and accessibility | Must | 5 | Verify 375/768/1366 px; usable navigation/cards/shortlist; alt text; keyboard operation; visible focus; readable text; no overflow. |
| #14 | Custom 404 and site metadata | Should | 2 | Custom unknown-route page; home link; favicon; title; meta description. |
| **Total** | **12 active stories** |  | **30** |  |

## Planning-poker procedure
1. Each participant independently selects a value using the team's agreed point scale (recommended Fibonacci: 1, 2, 3, 5, 8, 13).
2. Reveal votes simultaneously.
3. Ask the highest and lowest voters to explain their assumptions.
4. Discuss scope, uncertainty, dependencies and test effort.
5. Vote again until the team agrees, or record the spread and unresolved assumptions.
6. Update the corresponding GitHub issue body and this table only after the team agrees.

## Two largest estimate rationales (initial decomposition; validate in poker)

### Issue #13 — Responsive layout and accessibility (5 proposed points)
This is the largest estimate because it spans several related but independently verifiable concerns: three viewport widths (375, 768 and 1366 px), responsive navigation and catalogue cards, shortlist usability, meaningful image alternatives, keyboard operation, focus visibility, readable typography and overflow checks. The effort is not only CSS adjustment; it includes testing and correcting regressions across breakpoints. A 5-point estimate is a reasonable initial planning hypothesis. The team should challenge whether existing components/design tokens reduce the effort or whether accessibility remediation raises uncertainty.

### Issue #4 — Product catalogue grid (3 proposed points; tied with #3, #5 and #10)
The catalogue grid must render all 12 exact source records, expose the required fields, handle images and alternative text, and remain responsive. The data accuracy requirement creates validation effort beyond a simple static card layout. Three points is a reasonable initial estimate if the data model is supplied by #2 and the visual components are reusable. If image sourcing or responsive layout is not ready, the team should discuss whether this story should be larger or split.

## Actual team vote record — complete during meeting
| Story | Participant / GitHub username | First vote | Discussion / assumption | Final vote |
|---|---|---:|---|---:|
| #13 | __________________ | ____ | __________________ | ____ |
| #13 | __________________ | ____ | __________________ | ____ |
| #13 | __________________ | ____ | __________________ | ____ |
| #4 | __________________ | ____ | __________________ | ____ |
| #4 | __________________ | ____ | __________________ | ____ |

Add rows for all participants and record the date, facilitator and final consensus. Do not leave the table as though a vote has occurred when it has not.
