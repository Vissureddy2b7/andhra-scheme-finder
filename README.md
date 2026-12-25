# Andhra scheme finder

An unofficial, searchable guide to Andhra Pradesh government schemes, in one static page. It is not a government website.

- Search in English or Telugu, and filter by group. Only schemes running now are shown.
- Each scheme lists its benefit, eligibility, how to apply and sources.
- No database, no build step, and no visitor details collected.

## Updating

Edit the scheme list (`const D=[...]`) in `public/index.html`, and change the "Last checked" date.

## Accuracy

Last checked 24 December 2026. Some entries rely on news reports or scheme guides and have not been confirmed against government orders. Confirm details with a village or ward secretariat.

## Hosting

Hosted on Render as a static site, set up by `render.yaml`. Render serves only the `public` folder and redeploys on each push to `main`.
