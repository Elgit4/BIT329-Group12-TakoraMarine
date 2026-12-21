# Sprint 1 Plan

Project: Takoradi Marine & Safety Supplies  
Course: BIT329 Agile Methodologies  
Sprint: Sprint 1  
Time box: Hours 1–5 in Part C of the assignment brief

## 1. Sprint Goal

Deliver the first working version of the static catalogue: customers can visit the homepage, browse all 12 supplied products and open a product detail view.

## 2. Selected Sprint Backlog

| Issue | Story | Estimate |
|---|---|---:|
| #2 | Prepare the 12 product catalogue data | 2 |
| #3 | Build the homepage | 3 |
| #4 | Build the product catalogue grid | 3 |
| #5 | Build the product details page | 3 |
| **Total** | **4 stories** | **11 points** |

The selected issues must remain in the Sprint 1 milestone or be clearly marked as Sprint 1 on the GitHub Project board.

## 3. Work Breakdown

### Issue #2 — Product data
- Enter all 12 supplied products in one structured local data source.
- Check every code, name, category, price and description against the assignment.
- Do not invent stock quantities or change catalogue facts.

### Issue #3 — Homepage
- Introduce Takoradi Marine & Safety Supplies.
- Feature three products from the supplied catalogue.
- Show each featured product's name, image and price.
- Link to the complete catalogue.

### Issue #4 — Catalogue grid
- Display all 12 products.
- Show the exact code, name, category, price and supplied description.
- Use a clear product grid that adapts to phone and desktop layouts.

### Issue #5 — Product details
- Open the correct product details from a catalogue card.
- Show the full description, price, category, code and product image.
- Include an add-to-shortlist entry point, ready to connect to the Sprint 2 shortlist feature.
- Show related products where available; do not duplicate products to reach a count.

## 4. Team Capacity and Ownership

- Team size: 5 members.
- Planned Sprint 1 commitment: 11 story points.
- Individual availability and working hours: to be confirmed by the team before the sprint starts.
- Story owners: to be assigned by the team in GitHub Issues.
- Each member must contribute code, commits and review evidence. Product Owner and Scrum Master roles do not exempt a member from technical contribution.

The 11-point commitment is a planning target, not a claim of measured team velocity. Revisit it if the team's actual availability does not support the work.

## 5. Main Risks and Responses

| Risk | Response |
|---|---|
| Product information is entered inaccurately | Verify all 12 records against the supplied catalogue before review. |
| Product images are unavailable or slow | Use suitable, credited images with meaningful alt text; keep the product catalogue usable if an image fails. |
| Product detail work is delayed by the shortlist feature | Build the detail view and its shortlist entry point now; implement persistent shortlist behaviour in Sprint 2. |
| Some categories have fewer than three other products for the related-products requirement | Show the available same-category products and ask the lecturer how to handle categories with fewer than three alternatives. Do not fabricate or duplicate products. |
| Team availability is lower than expected | Confirm capacity at planning and reduce or renegotiate scope rather than silently missing the sprint goal. |
| The deployment address or hosting access is not ready | Confirm the team's allocated ifnotus.space address and access early; prepare the static build for deployment. |

## 6. Scrum Events and Evidence

During Sprint 1 the team will:
- Hold a start-of-sprint stand-up and a midpoint stand-up.
- Record what each member completed, what they will do next and any blockers in `docs/standups.md`.
- Demonstrate the working increment at Sprint Review.
- Record feedback and unfinished work in `docs/sprint-1-review.md`.
- Hold a retrospective and record at least two actionable improvements in `docs/retro-1.md`.

Record actual event times, decisions, owners, commits and pull requests when they happen. Do not create retrospective or stand-up records in advance as if the events have already occurred.

## 7. Sprint 1 Acceptance

Sprint 1 meets its goal when:
- All 12 supplied products are represented accurately in the local data source.
- The homepage shows three featured products and links to the catalogue.
- The catalogue displays all 12 products with the required supplied information.
- Selecting a catalogue card opens the correct product detail view.
- The first static build can be demonstrated and prepared for the team's allocated deployment address.
- Work is committed through feature branches and reviewed pull requests.

## 8. Schedule Note

Part C places Sprint 1 in hours 1–5 and Sprint 2 in hours 6–10, while the instructions elsewhere refer to a 9-hour submission window and Part C extends through hour 12. The team must confirm the controlling duration and actual deadline with the lecturer before relying on the schedule.
