# Product Backlog

Project: Takoradi Marine & Safety Supplies  
Course: BIT329 Agile Methodologies

This is the refined 12-story product backlog tracked through GitHub Issues. Priority is MoSCoW; estimates are relative story points.

## Backlog Summary

| Issue | Story | Priority | Points | Sprint |
|---|---|---|---:|---|
| [#2](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/2) | Prepare the 12 product catalogue data | Must | 2 | 1 |
| [#3](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/3) | Build the homepage | Must | 3 | 1 |
| [#4](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/4) | Build the product catalogue grid | Must | 3 | 1 |
| [#5](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/5) | Build the product details page | Must | 3 | 1 |
| [#6](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/6) | Implement product search | Must | 2 | 2 |
| [#8](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/8) | Implement category filtering | Must | 2 | 2 |
| [#9](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/9) | Implement product sorting | Must | 2 | 2 |
| [#10](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/10) | Implement product shortlist | Must | 3 | 2 |
| [#11](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/11) | Save shortlist after reload | Must | 2 | 2 |
| [#12](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/12) | Filter reset and empty results state | Should | 1 | 2 |
| [#13](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/13) | Responsive layout and accessibility | Must | 5 | 2 |
| [#14](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/14) | Custom 404 and site metadata | Should | 2 | 2 |
| **Total** | **12 active stories** |  | **30** |  |

## Detailed User Stories

### US01 — Issue #2: Product catalogue data
**As a customer,** I want to view all 12 supplied products with accurate information so that I can trust the catalogue.

Acceptance criteria:
- Include every product in the supplied catalogue.
- Preserve each product code, name, category, price and description exactly.
- Store product records in one structured local data source.
- Do not invent stock quantities or additional product facts.

Priority: Must | Estimate: 2 points | Sprint: 1

### US02 — Issue #3: Homepage
**As a customer,** I want a homepage that introduces the shop and highlights three featured products so that I can discover products quickly.

Acceptance criteria:
- Display the name Takoradi Marine & Safety Supplies.
- Show three products selected from the supplied catalogue.
- Show each featured product's name, image and price.
- Provide a clear link to the full catalogue.
- Keep the homepage usable on mobile and desktop.

Priority: Must | Estimate: 3 points | Sprint: 1

### US03 — Issue #4: Product catalogue grid
**As a customer,** I want to browse all products so that I can find the equipment I need.

Acceptance criteria:
- Display all 12 supplied products.
- Display exact product code, name, category, price and description.
- Show suitable product images with meaningful alternative text.
- Use an organised responsive product grid.
- Do not alter product information supplied by the lecturer.

Priority: Must | Estimate: 3 points | Sprint: 1

### US04 — Issue #5: Product details
**As a customer,** I want to view complete product information before deciding what to select.

Acceptance criteria:
- Open the correct detail view from a catalogue card.
- Display the full product name, code, category, price and supplied description.
- Display a suitable product image.
- Provide an add-to-shortlist control.
- Show available products from the same category as related products.
- Do not duplicate products or invent catalogue entries.

Priority: Must | Estimate: 3 points | Sprint: 1

### US05 — Issue #6: Product search
**As a customer,** I want to search for products by name or product code.

Acceptance criteria:
- Provide a search input on the catalogue.
- Match product names and product codes.
- Make matching case-insensitive.
- Show a helpful message when no products match.

Priority: Must | Estimate: 2 points | Sprint: 2

### US06 — Issue #8: Category filtering
**As a customer,** I want to filter products by category so I can find specific equipment easily.

Acceptance criteria:
- Display the categories present in the supplied catalogue.
- Allow customers to select a category.
- Show only products in the selected category.
- Allow customers to clear the category filter.
- Work together with product search.

Priority: Must | Estimate: 2 points | Sprint: 2

### US07 — Issue #9: Product sorting
**As a customer,** I want to sort products by price or name so I can find products easily.

Acceptance criteria:
- Allow sorting by product name and price.
- Support ascending and descending order.
- Update the catalogue when sorting changes.
- Work together with search and category filtering.

Priority: Must | Estimate: 2 points | Sprint: 2

### US08 — Issue #10: Product shortlist
**As a customer,** I want to add and remove products from a shortlist so I can remember products I am interested in.

Acceptance criteria:
- Allow customers to add products to a shortlist.
- Allow customers to remove products.
- Display the shortlist count.
- Provide a separate shortlist page or drawer.
- Allow customers to review their selected products.

Priority: Must | Estimate: 3 points | Sprint: 2

### US09 — Issue #11: Shortlist persistence
**As a customer,** I want my shortlisted products to remain saved after I reload the page so I do not lose my selections.

Acceptance criteria:
- Save shortlisted product codes in browser local storage.
- Restore the shortlist after a page reload.
- Keep the count accurate after restoration.
- Update saved data when products are removed.
- Handle an empty shortlist without errors.

Priority: Must | Estimate: 2 points | Sprint: 2

### US10 — Issue #12: Filter reset and empty state
**As a customer,** I want to clear catalogue filters and understand when no products match so I can continue browsing easily.

Acceptance criteria:
- Provide a clear/reset control for active search and category filters.
- Reset returns the catalogue to the complete product list.
- Show a useful empty state when no products match.
- Provide a clear action from the empty state.
- Keep search, filtering and sorting compatible.

Priority: Should | Estimate: 1 point | Sprint: 2

### US11 — Issue #13: Responsive layout and accessibility
**As a customer using a phone, tablet or laptop,** I want the catalogue to be easy to view and operate on my device.

Acceptance criteria:
- Test at 375 px, 768 px and 1366 px.
- Keep navigation, product cards and controls usable at those widths.
- Provide meaningful alt text for informative images.
- Make controls keyboard accessible.
- Provide visible focus states and readable text.
- Check for horizontal overflow and layout defects.

Priority: Must | Estimate: 5 points | Sprint: 2

### US12 — Issue #14: Custom 404 and site metadata
**As a visitor,** I want clear feedback when I open an invalid page and meaningful browser information.

Acceptance criteria:
- Display a custom 404 page for unknown routes.
- Include a working link to the homepage.
- Add a favicon.
- Set an appropriate page title.
- Add a meta description.

Priority: Should | Estimate: 2 points | Sprint: 2

## Sprint Estimates

- Sprint 1: US01–US04 = 11 points.
- Sprint 2: US05–US12 = 19 points.
- Total: 30 points across 12 active stories.

## Backlog Notes

- Issue #1 was an earlier connector-created duplicate and Issue #7 is a closed duplicate of product search. They are excluded from the 12 active stories.
- Some supplied categories contain fewer than four products. Therefore, three other products from the same category cannot be shown for every product using the supplied catalogue alone. Ask the lecturer how to handle this; do not duplicate or invent products.
- The case is a static catalogue with no database server and no online payment.
- Refine this backlog after Sprint 1 review and record changes with reasons.
