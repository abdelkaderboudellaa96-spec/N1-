# اختر شكل مؤسستك — N1 Co-work Space

An Arabic advisory tool from **N1 Co-work Space** (Laghouat, Algeria). A visitor describes their business and gets the best-fitting Algerian legal form (auto-entrepreneur, sole trader under IFU, EURL, SARL, SPA, SPAS), with:

- annual taxes compared across every eligible form;
- creation costs (notary, CNRC) and the first-year saving of N1 domiciliation versus renting a shop;
- the founding steps for the recommended form.

It is a single static page (`index.html`) with no build step. Motion uses GSAP and ScrollTrigger, and smooth scrolling uses Lenis, both loaded from a CDN.

## Pages

- `index.html`: the legal-form advisor.
- `contact.html`: contact form; sends the visitor's details (and, if they choose, their advisor result) by email through Web3Forms.
- `booking.html`: booking for an office, the meeting room or an expert session, with a calendar, time slots and a live price estimate. A booking is a request sent by email and confirmed by phone.

Both forms need a Web3Forms access key in the `ACCESS_KEY` constant near the top of their script. Booking prices and opening hours are in the `CFG` object in `booking.html`.

## Updating the figures

All tax rates, caps and fees are in one object, `C`, at the top of the page script. Update it when each year's finance law (قانون المالية) is published.

## Older designs

`v2-consulting.html`, `v3-brand.html` and `v4-road.html` are earlier design versions, kept for reference.

> The tool gives guidance only; the figures are estimates and do not replace an accountant or notary.
