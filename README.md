# اختر شكل مؤسستك — N1 Co-work Space

An Arabic advisory tool from **N1 Co-work Space** (Laghouat, Algeria). A visitor describes their business and gets the best-fitting Algerian legal form (auto-entrepreneur, sole trader under IFU, EURL, SARL, SPA, SPAS), with:

- annual taxes compared across every eligible form;
- creation costs (notary, CNRC) and the first-year saving of N1 domiciliation versus renting a shop;
- the founding steps for the recommended form.

It is a single static page (`index.html`) with no build step. Motion uses GSAP and ScrollTrigger, and smooth scrolling uses Lenis, both loaded from a CDN.

## Updating the figures

All tax rates, caps and fees are in one object, `C`, at the top of the page script. Update it when each year's finance law (قانون المالية) is published.

## Older designs

`v2-consulting.html`, `v3-brand.html` and `v4-road.html` are earlier design versions, kept for reference.

> The tool gives guidance only; the figures are estimates and do not replace an accountant or notary.
