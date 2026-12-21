# Sprint 2 Plan

Project: Takoradi Marine & Safety Supplies  
Course: BIT329 Agile Methodologies  
Sprint: Sprint 2  
Time box: Hours 6–10 in Part C of the assignment brief

## 1. Sprint Goal

Complete the catalogue's interactive browsing features, persistent shortlist, responsive and accessibility improvements, and final site details so the product can be tested and prepared for final deployment.

## 2. Proposed Sprint Backlog

These items are the proposed Sprint 2 selection based on the current product backlog. The team must confirm or adjust them after the Sprint 1 Review and record any changes agreed there.

| Issue | Story | Estimate |
|---|---|---:|
| #6 | Implement product search by name or code | 2 |
| #8 | Implement category filtering | 2 |
| #9 | Implement product sorting | 2 |
| #10 | Implement product shortlist | 3 |
| #11 | Save shortlist after page reload | 2 |
| #12 | Add filter reset and empty results state | 1 |
| #13 | Improve responsive layout and accessibility | 5 |
| #14 | Add custom 404 page and site metadata | 2 |
| **Total** | **8 stories** | **19 points** |

## 3. Work Breakdown

### Issue #6 — Product search
- Search by product name or product code.
- Make matching case-insensitive.
- Show a helpful message when no products match.

### Issue #8 — Category filtering
- Show the categories present in the supplied catalogue.
- Filter the product list by the selected category.
- Allow the customer to clear the selected category.
- Ensure category filtering works together with search.

### Issue #9 — Product sorting
- Sort by product name and by price.
- Support ascending and descending order.
- Apply sorting to the currently filtered results.

### Issue #10 — Product shortlist
- Allow customers to add and remove products.
- Show the number of shortlisted products.
- Provide a shortlist page or drawer.
- Let customers review their selected products.

### Issue #11 — Shortlist persistence
- Store shortlisted product codes in browser local storage.
- Restore the shortlist after a page reload.
- Keep the shortlist count accurate.
- Update saved data when a product is removed.

### Issue #12 — Reset and empty state
- Provide a clear/reset action for search and category filters.
- Show a useful empty state when no products match.
- Let customers return to the full catalogue.
- Keep search, category filtering and sorting compatible.

### Issue #13 — Responsive layout and accessibility
- Test at 375 px, 768 px and 1366 px.
- Keep navigation and product controls usable at all three widths.
- Provide meaningful alt text for informative images.
- Support keyboard operation and visible focus states.
- Check text readability and layout overflow.

### Issue #14 — 404 and site metadata
- Add a custom 404 page with a route back to the homepage.
- Add a favicon.
- Set a suitable page title and meta description.
- Verify that page routes and assets load correctly after deployment.

## 4. Team Capacity and Ownership

- Team size: 5 members.
- Proposed Sprint 2 commitment: 19 story points.
- Confirm actual member availability and capacity after the Sprint 1 Review.
- Assign each issue to an agreed team member in GitHub.
- Every member must contribute code, commits and review evidence.
- Product Owner and Scrum Master roles do not exempt a member from technical contribution.

The 19-point figure is a proposed scope total, not measured team velocity. Reconsider the commitment if Sprint 1 results or actual team availability show that it is unrealistic.

## 5. Dependencies and Risks

| Dependency or risk | Response |
|---|---|
| Search, filtering and sorting must work together | Use one consistent filtered product list and apply sorting to its results. Test combined controls. |
| Shortlist persistence depends on shortlist functionality | Implement add/remove behaviour first, then persist product codes in local storage. |
| Reset behaviour can conflict with active controls | Define clearly which controls reset and test the full catalogue is restored. |
| Related-products requirement asks for three same-category products, but some categories contain fewer alternatives | Show all available same-category products and seek lecturer guidance for the remaining recommendations. Do not duplicate or invent products. |
| Accessibility and responsive issues may be discovered late | Test incrementally at the required widths and fix issues before final QA. |
| Deployment configuration or allocated address may not be ready | Confirm the team's allocated ifnotus.space address and test the production URL in a private browser window. |
| The sprint commitment may exceed team capacity | Reassess scope after Sprint 1 and record any agreed changes and reasons. |

## 6. Scrum Events and Evidence

During Sprint 2 the team will:
- Hold two stand-ups: one near the start and one at the midpoint.
- Record completed work, next work, blockers and decisions in `docs/standups.md`.
- Demonstrate the Sprint 2 increment at the Sprint Review.
- Record demonstrated features, feedback and unfinished work in `docs/sprint-2-review.md`.
- Hold a retrospective and record improvements in `docs/retro-2.md`.
- State which Sprint 1 retrospective actions were completed and which were carried forward, with reasons.

Record actual event times, decisions, owners, commits and pull requests when they occur. Do not invent stand-up, review or retrospective outcomes in advance.

## 7. Sprint 2 Acceptance

Sprint 2 meets its goal when:
- Customers can search by product name and code.
- Category filtering and sorting work, including in combination with search.
- Customers can add, remove and view shortlisted products.
- The shortlist survives a page reload.
- Reset and empty-result states work correctly.
- The website passes checks at 375 px, 768 px and 1366 px.
- Keyboard accessibility, image alt text and visible focus states are checked.
- The custom 404 page, favicon, page title and meta description are present.
- The final static build is deployed to the team's allocated ifnotus.space HTTPS address and tested.
- The team has prepared final QA evidence and a v1.0 release after deployment.

## 8. Schedule Note

Part C places Sprint 2 in hours 6–10 and the final QA and handover afterwards. The paper also describes the practical as a 9-hour take-home in some sections, gives a 12-hour schedule in Part C and Part F, and lists a submission date that conflicts with its stated January 2027 issue date. Confirm the controlling duration and actual deadline with the lecturer before relying on these hours.
