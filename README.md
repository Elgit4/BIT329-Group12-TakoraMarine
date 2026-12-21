# Takoradi Marine & Safety Supplies Catalogue

**Course:** BIT329 Agile Methodologies  
**Project:** Takoradi Marine & Safety Supplies product catalogue  
**Group:** Group 12  
**Repository:** https://github.com/Elgit4/BIT329-Group12-TakoraMarine

## 1. Project Overview

This project is a static product catalogue for Takoradi Marine & Safety Supplies. It is intended to help fishing crews and small boat owners browse the supplied marine safety and boat equipment catalogue before travelling to the shop.

The brief describes a catalogue, not a full e-commerce platform. The application does not require customer accounts, online payment, a database server or live stock management.

## 2. Required Catalogue

The catalogue must contain all 12 products exactly as supplied in the assessment brief, preserving product code, name, category, price and description.

See [docs/product-catalogue-source.md](docs/product-catalogue-source.md) for the checked source data.

## 3. Required Features

- Homepage with three featured products and a link to the catalogue.
- Catalogue grid showing all 12 products.
- Product detail view with full product information.
- Search by product name or code.
- Category filtering.
- Sorting by product name or price.
- Reset control and helpful empty state.
- Shortlist with add/remove, count and its own page or drawer.
- Shortlist persistence after reload using browser local storage.
- Responsive layouts at 375 px, 768 px and 1366 px.
- Keyboard-accessible controls and meaningful image alt text.
- Custom 404 page, favicon, page title and meta description.

## 4. Technology and Scope

The planned implementation uses React, TypeScript and Vite as a static frontend. Product data is stored locally in the application. Shortlist selections are stored in browser local storage.

This repository is being prepared for an academic demonstration. The team has not requested a real production deployment. The assessment brief allocates 10 marks to deployment on the team's assigned `ifnotus.space` URL, so choosing not to deploy may reduce the available mark.

## 5. Local Setup

After the frontend source has been added to the repository:

```bash
cd frontend
npm install
npm run dev
```

To create and preview a static production build locally:

```bash
npm run build
npm run preview
```

The exact commands should be confirmed against the final frontend `package.json`.

## 6. Repository Structure

- `frontend/` — static web application source (to be added).
- `public/` — images, favicon and other static assets (to be added).
- `docs/` — product vision, backlog, team agreements, sprint plans, Scrum evidence, reviews, retrospectives and handover documents.

## 7. Team

See:
- [Team members and Scrum roles](docs/team.md)
- [Team charter](docs/team-charter.md)

GitHub usernames and Scrum role assignments must be confirmed with all members before submission.

## 8. Agile and Submission Documentation

- [Documentation index](docs/README.md)

- [Product vision](docs/product-vision.md)
- [Product catalogue source of truth](docs/product-catalogue-source.md)
- [Product backlog](docs/backlog.md)
- [Definition of Done](docs/definition-of-done.md)
- [Sprint 1 plan](docs/sprint-1-plan.md)
- [Sprint 2 plan](docs/sprint-2-plan.md)
- [Stand-up log](docs/standups.md)
- [Sprint 1 review](docs/sprint-1-review.md)
- [Sprint 1 retrospective](docs/retro-1.md)
- [Sprint 2 review](docs/sprint-2-review.md)
- [Sprint 2 retrospective](docs/retro-2.md)
- [Quality assurance test plan](docs/qa-test-plan.md)
- [Individual contribution log](docs/contribution-log.md)
- [Demo recording script](docs/demo-script.md)
- [Peer assessment](docs/peer-assessment.md)
- [Final submission checklist](docs/submission-checklist.md)
- [Submission message template](docs/submission-message.md)
- [Individual reflections folder](docs/reflections/)
- [Group declaration text](docs/group-declaration.md) — use the separate `declaration.docx` file for the required signed DOCX in the final ZIP.

Meeting records, test results, individual reflections, peer assessments, pull request reviews, signatures and demo evidence must be completed from the team's actual work. Templates are not proof that an activity occurred.

## 9. GitHub Collaboration

The team should use feature branches for substantial changes, meaningful commits, pull requests and peer reviews. Every member must make technical contributions, author at least one pull request and have at least one pull request reviewed by another member.

Create the `v1.0` release tag only after the final build and agreed checks are complete.

## 10. Acknowledgements

The supplied product data and assessment requirements come from the BIT329 Agile Take-Home brief. AI assistance was used to help prepare project planning and documentation. Any AI-assisted code, external libraries, images, tutorials or snippets used in the final application must be acknowledged. Every member must understand and be able to explain the work they submit.
