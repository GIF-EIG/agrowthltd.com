# AGrowth Website V22

V22 is based on V21 and preserves the Cloudflare Worker setup, clean URLs, SEO metadata, animations, product-card spacing, enquiry form, responsive layout, updated address, Home quality section, Product certification section, and Our Story dryer image.

## V22 updates
- Home and Product: replaced the S-Mark asset with the latest approved transparent RSB Standardisation Mark image.
- Home and Product: use the selected RSB Single Quality Mark for ISO 22000.
- Desktop header: navigation is centered within the remaining header space after accounting for the AGrowth logo area.
- Product ISO certification: `Standard:` is displayed on its own line, followed by `RS ISO 22000: 2018/Amd 1: 2024`.
- Product certification closing statement remains unchanged, is slightly larger, and stays on one line at desktop widths.
- Cache-busting references updated to V22.

## V23 updates (SEO and performance)
- Images: header/footer logo now `assets/logo.webp` (600 px); certification marks and the About family photo converted to WebP; images below the first one on each page load lazily.
- Wording: home kicker, Whole Grain card and Fortified card; product heading "NURIRA MAIZE FLOUR"; "Whole Grain Maize Flour" used consistently; Fortified nutrients named on Product and Business pages.
- Contact: new "Wholesale and Institutional Orders" block (styles at the end of `style.css`).
- Structured data: organization marked as LocalBusiness with location, opening hours (Mon–Fri 08:00–17:00) and Google Maps link.
- `news.html` redirect and canonical now point to `/inside`; sitemap dates updated.
- Repository: removed the outdated top-level copies of the site (only `public/` is deployed) and 69 unused image files. The unpublished story is kept in `drafts/`.

**Edit files in `public/` only** — that is the folder Cloudflare serves.

## Deployment
Use the same Cloudflare deployment workflow as prior versions. The site remains rooted in `public/` and uses `src/index.js` for the enquiry API.
