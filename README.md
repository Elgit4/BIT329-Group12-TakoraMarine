# Takoradi Marine & Safety Supplies Catalogue

BIT329 Agile Methodologies group take-home project.

## Project overview

A responsive, static product catalogue for Takoradi Marine & Safety Supplies. It is intended to help fishing crews and small boat owners browse the supplied marine safety and boat equipment catalogue before visiting the shop.

This is an academic demonstration project. It does not process payments, maintain live stock, create customer accounts or connect to a production database.

## Catalogue requirements

The application will include all 12 products exactly as supplied in the assignment, preserving each product's code, name, category, GHS price and description.

Planned features:
- Homepage with three featured products.
- Catalogue grid and product detail view.
- Search by product name or code.
- Category filtering and price/name sorting.
- Product shortlist with browser-local persistence.
- Responsive layouts at 375 px, 768 px and 1366 px.
- Accessible controls, custom 404 page, favicon and page metadata.

## Technology

The planned implementation is a static frontend using React, TypeScript and Vite. Product information will be stored locally in the application. The shortlist will use browser local storage.

No backend, database server or online payment integration is required by the case.

## Run locally

After the frontend application has been added to the repository:

```bash
npm install
npm run dev
```

Create a production-ready static build locally with:

```bash
npm run build
npm run preview
```

The build output is a static site. A live production deployment is not part of the current local demonstration setup.

## Repository structure

- `src/` — application source code.
- `public/` — static assets such as images and favicon.
- `docs/` — product vision, backlog, team agreements, sprint plans, stand-up logs, reviews, retrospectives and contribution records.

## Agile evidence

The GitHub repository and project board are used to track the product backlog, sprint work, issues, branches, pull requests, reviews and commits. Meeting records, reviews, retrospectives and individual reflections must be completed from the team's actual activities.

## Team

See [docs/team.md](docs/team.md) and [docs/team-charter.md](docs/team-charter.md).

## Documentation

- [Product vision](docs/product-vision.md)
- [Product backlog](docs/backlog.md)
- [Definition of Done](docs/definition-of-done.md)
- [Sprint 1 plan](docs/sprint-1-plan.md)
- [Sprint 2 plan](docs/sprint-2-plan.md)
- [Stand-up log](docs/standups.md)

## Acknowledgements

The supplied product catalogue and assessment requirements are from the BIT329 Agile Take-Home brief. AI assistance was used to support project planning and documentation. The team is responsible for reviewing, understanding, testing and acknowledging any AI-assisted implementation or external assets before submission.
