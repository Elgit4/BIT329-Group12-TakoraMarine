# Refined Backlog, Acceptance Criteria and Individual Estimates

**Project:** Takoradi Marine & Safety Supplies  
**Estimator / owner:** Elvis Nyarko Boateng — BC/ITN/24/120 — @Elgit4  
**Active scope:** 12 stories; 30 story points  
**Estimation scale:** Fibonacci (1, 2, 3, 5, 8, 13)

## Estimation method

Planning poker ordinarily uses simultaneous independent estimates from multiple participants, followed by discussion of high and low votes. This submission has one contributor, so the process is adapted as a **single-estimator planning-poker exercise**: each story is considered against the same Fibonacci scale, scope, dependencies, implementation effort, uncertainty and test effort. There is one estimate per story; there are no invented second votes or consensus claims.

The point values already recorded in the GitHub backlog are retained as the individual baseline estimates. They are relative effort estimates, not hours.

## Refined backlog

| Issue | User story | Priority | Points | Sprint |
|---|---|---:|---:|---:|
| [#2](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/2) | Prepare the 12 product catalogue data | Must | 2 | 1 |
| [#3](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/3) | Build the homepage | Must | 3 | 1 |
| [#4](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/4) | Build the product catalogue grid | Must | 3 | 1 |
| [#5](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/5) | Build the product details page | Must | 3 | 1 |
| [#6](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/6) | Implement product search | Must | 2 | 2 |
| [#8](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/8) | Implement category filtering | Must | 2 | 2 |
| [#9](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/9) | Implement product sorting | Must | 2 | 2 |
| [#10](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/10) | Implement product shortlist | Must | 3 | 2 |
| [#11](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/11) | Save the shortlist after page reload | Must | 2 | 2 |
| [#12](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/12) | Filter reset and empty results state | Should | 1 | 2 |
| [#13](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/13) | Responsive layout and accessibility | Must | 5 | 2 |
| [#14](https://github.com/Elgit4/BIT329-Group12-TakoraMarine/issues/14) | Custom 404 page and site metadata | Should | 2 | 2 |
| **Total** | **12 stories** |  | **30** |  |

## Testable acceptance criteria

### #2 — Product catalogue data (2 points)
- Include exactly the 12 products supplied for the assignment.
- Preserve each product code, product name, category, price and description exactly as supplied.
- Store the records in one structured local data source that can be imported by the catalogue views.
- Validate that all 12 records have the required fields and unique product codes.
- Do not invent stock quantities, specifications or other product facts.

### #3 — Homepage (3 points)
- Display the shop name, Takoradi Marine & Safety Supplies.
- Feature three products that exist in the supplied catalogue.
- Show each featured product's name, image and price.
- Provide a working link or button to the full catalogue.
- Verify the layout and controls at mobile and desktop widths.

### #4 — Product catalogue grid (3 points)
- Render all 12 supplied products from the structured data source.
- Display product image, name, price, code, category and the supplied description.
- Provide meaningful alternative text for informative product images.
- Use a consistent grid with no clipped content or horizontal overflow at mobile and desktop widths.
- Confirm the displayed product details match the source catalogue.

### #5 — Product details (3 points)
- Open the correct detail view when a catalogue item is selected.
- Display the selected product's full name, image, code, category, price and complete supplied description.
- Provide a working add-to-shortlist control.
- Show related products only when valid related catalogue items exist.
- Provide a clear route back to the catalogue.

### #6 — Product search (2 points)
- Provide a search input on the catalogue.
- Match against both product name and product code.
- Match without case sensitivity and trim unnecessary leading/trailing spaces.
- Update visible results when the query changes.
- Show a clear no-results message when no product matches.

### #8 — Category filtering (2 points)
- Derive the category options from the supplied catalogue rather than hard-coding unsupported categories.
- Selecting a category displays only products in that category.
- Provide a clear/reset action for the category filter.
- Combine category filtering with the search query without one control unexpectedly clearing the other.

### #9 — Product sorting (2 points)
- Support sorting by product name and price.
- Support ascending and descending order for both sort keys.
- Apply sorting to the currently filtered/search-matched result set.
- Keep the displayed result set correct when sorting is changed.
- Handle equal values consistently without dropping products.

### #10 — Product shortlist (3 points)
- Allow a customer to add a product to the shortlist.
- Allow a customer to remove a previously shortlisted product.
- Prevent duplicate entries for the same product code.
- Display an accurate shortlist count.
- Provide a dedicated shortlist page or drawer that lists selected products and their relevant details.

### #11 — Shortlist persistence (2 points)
- Save shortlisted product codes in browser local storage.
- Restore the shortlist when the application is refreshed or reopened in the same browser.
- Reconcile restored codes against the current catalogue so invalid codes do not break the page.
- Keep the visible count accurate after restoration.
- Persist additions and removals and handle an empty shortlist without errors.

### #12 — Filter reset and empty state (1 point)
- Provide a single clear/reset control for active search and category filter criteria.
- Reset restores the complete product list and the default sort order.
- Display a helpful empty-state message when no products match.
- Include a clear action directly from the empty state.
- Keep search, filtering and sorting controls compatible.

### #13 — Responsive layout and accessibility (5 points)
- Verify the application at 375 px, 768 px and 1366 px viewport widths.
- Keep navigation, product cards, search/filter controls and shortlist interactions usable at each width.
- Supply meaningful alt text for informative images; decorative images must not create redundant announcements.
- Make interactive controls operable by keyboard.
- Provide visible keyboard focus indicators and readable text/contrast.
- Check for horizontal overflow, clipped content and inaccessible controls at each viewport.
- Record the test result for each width and each accessibility check.

### #14 — Custom 404 and metadata (2 points)
- Display a custom not-found page for unsupported routes.
- Provide a working link back to the homepage.
- Include a valid favicon.
- Set a meaningful document title.
- Add a concise meta description that accurately describes the shop catalogue.

## Individual estimate register

| Issue | Estimate | Main effort driver | Confidence |
|---|---:|---|---|
| #2 | 2 | Data entry, field validation and source accuracy | High |
| #3 | 3 | Homepage layout, featured data and responsive checks | Medium |
| #4 | 3 | Reusable product cards, all 12 records and responsive grid | Medium |
| #5 | 3 | Route/detail state, related items and shortlist integration | Medium |
| #6 | 2 | Case-insensitive code/name matching and empty state | High |
| #8 | 2 | Category derivation and combined filtering | High |
| #9 | 2 | Two sort keys, direction control and filtered-list integration | High |
| #10 | 3 | Add/remove state, duplicate prevention and shortlist view | Medium |
| #11 | 2 | Local-storage lifecycle and invalid-data handling | Medium |
| #12 | 1 | Reset behaviour and empty-state action | High |
| #13 | 5 | Three viewports, keyboard access, focus, contrast and regression testing | Medium |
| #14 | 2 | Unknown-route handling and document metadata | High |

## Two largest estimates — reasoning

### #13 — Responsive layout and accessibility (5 points)
This is the largest story because it crosses the whole interface rather than one isolated component. It requires checks at three target widths, responsive navigation and cards, shortlist usability, alternative text, keyboard operation, visible focus, readable contrast and overflow testing. The estimate includes correction and regression checks, not just initial CSS changes. Five points reflects the breadth and interaction risk. It should be split if implementation reveals that accessibility remediation or responsive restructuring is independently substantial.

### #4 — Product catalogue grid (3 points)
The grid must render all 12 records accurately, expose several required fields, use suitable images and alt text, and remain usable at mobile and desktop widths. It depends on the structured data in #2. Three points is appropriate if the data model and reusable card component are straightforward. Image sourcing or complex card behaviour would increase uncertainty and should trigger re-estimation.

## Estimate control

The 30-point total is a baseline. Re-estimate only when acceptance criteria or scope materially change; record the reason and update the issue and forecast together. Do not change estimates merely to make actual velocity match the forecast.