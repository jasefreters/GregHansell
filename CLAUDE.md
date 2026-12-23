# Greg Hansell website: guidance for changes

Astro site for a living Australian painter, published to GitHub Pages by the workflow in `.github/workflows/`. `PRODUCT.md` has the purpose, audience and principles; `README.md` is the guide for the family members who edit it.

- **Ask first.** Anything that changes how the site looks or works is shown to Jason as a plain before-and-after, and waits for a yes. Tests, notes and fixes nobody sees can go ahead.
- Australian spelling. Plain words, no Oxford comma.
- This repository and its website are public: no student information, passwords or private details.
- **Only true, sourced facts.** The source of truth is the 2024 monograph. Never write an artist statement, a quote, a price or a date that isn't there; leave it out instead.
- Every photo carries its credit and a description of what it shows (`imageAlt`).
- Editors use GitHub in a browser, so content stays in simple Markdown files with the fields in `src/content.config.ts`.
- Facts for search engines are built in `src/layouts/BaseLayout.astro`, the work pages and the book page from what's already on the page. Don't type extra ones.

## Before publishing

`npm ci && npm run build` must finish with no errors. Check the changed page on a phone-sized screen, light and dark.
