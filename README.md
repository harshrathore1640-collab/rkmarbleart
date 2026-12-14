# RK Marble Art — Premium Catalogue Website

A responsive, static, inquiry-first website for RK Marble Art.

## Business links
- Instagram: https://www.instagram.com/rk_marbal_art/
- WhatsApp / phone: +91 76655 04881 (transcribed from provided Instagram screenshot; verify before publishing)
- No checkout or payment collection; enquiry goes directly to WhatsApp.

## Features
- Premium dark forest-green, cream and brass palette
- Responsive hero, collection, about, workshop, custom-order CTA, FAQs, contact, footer
- 12 product records based on visible social-profile screenshot (names are descriptive editorial labels, not verified SKU names)
- Functional product category filters and details modal
- Contextual WhatsApp enquiry messages per product
- Mobile navigation and keyboard access
- Basic SEO metadata and schema.org Store markup
- No server, database, or build step; deploy to Cloudflare Pages Static Assets / GitHub Pages

## Required visual asset
Place the optimized photo contact sheet at `assets/catalog-sprite.webp` before publishing. It is a **3-column × 4-row** sprite comprising crops from the supplied Instagram screenshot in screenshot order, with dimensions 522 × 880 px. Without that asset the product and workshop image areas will not display correctly. Source screenshot crops are low resolution; replace them with original approved Instagram/product photographs for production. This repository commit contains the HTML/CSS/JS; the screenshot-derived binary media is delivered separately.

## Media: the account's own Instagram photos

All 82 photos under `media/` are the RK Marble Art account's own Instagram posts (shortcode = file name, e.g. `media/DgNgSVpyNA5.jpg`), downloaded at 1080px through the signed-in Instagram session — Instagram's signed CDN links expire, so the files live in the repo instead of being hot-linked.

Where they are used:
- `script.js` → the 12 product cards and their modal (each product has `img`), hero, story and craft sections, and a 12-image gallery section (`#gallery`).
- `index.html` → hero / story / craft background images and the gallery grid.
- `styles.css` → the old `assets/catalog-sprite.webp` contact-sheet backgrounds are gone; everything uses real `<img>` elements or direct background images.

Notes:
- Photos are the 640–1080px versions Instagram serves; some are 640px wide.
- 82 of the account's 107 posts are included (the grid would not load further back).
- Product names and descriptions are editorial labels, not verified SKU names.

## Local preview
Open `index.html` in a browser or run `python -m http.server 8000` from this directory.

## Release checklist
- [ ] Upload `assets/catalog-sprite.webp` and verify all 12 image tiles.
- [ ] Replace compressed screenshots with licensed high-resolution original product photos.
- [ ] Verify contact number, business address, shipping availability, product specs.
- [ ] Test responsive layout, all category filters and WhatsApp links.
- [ ] Connect hosting and HTTPS domain.

Prices, company location, shipping promises, customer testimonials, and unverified claims are intentionally omitted.
