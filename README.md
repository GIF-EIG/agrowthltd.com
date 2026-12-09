# AGrowth Website V22

V22 is based on V21 and preserves the Cloudflare Worker setup, clean URLs, SEO metadata, animations, product-card spacing, enquiry form, responsive layout, updated address, Home quality section, Product certification section, and Our Story dryer image.

## V22 updates
- Home and Product: replaced the S-Mark asset with the latest approved transparent RSB Standardisation Mark image.
- Home and Product: use the selected RSB Single Quality Mark for ISO 22000.
- Desktop header: navigation is centered within the remaining header space after accounting for the AGrowth logo area.
- Product ISO certification: `Standard:` is displayed on its own line, followed by `RS ISO 22000: 2018/Amd 1: 2024`.
- Product certification closing statement remains unchanged, is slightly larger, and stays on one line at desktop widths.
- Cache-busting references updated to V22.

## Deployment
Use the same Cloudflare deployment workflow as prior versions. The site remains rooted in `public/` and uses `src/index.js` for the enquiry API.
