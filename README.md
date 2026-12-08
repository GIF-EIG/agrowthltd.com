# AGrowth Website V21

V21 is based on V20 and preserves the existing Cloudflare Worker setup, clean URLs, SEO metadata, page animations, product-card spacing, enquiry form, and responsive layout.

## V21 updates
- Updated official address across all visible footers, Contact page, and Organization JSON-LD:
  - Plot No. 1509, Kayumba, Musave,
  - Bumbogo (KSEZ Area), Kigali, Rwanda
- Centered the desktop top navigation while keeping the AGrowth logo at left.
- Home: integrated quality certifications into the existing RWANDA Standard Quality section.
  - RSB Single Quality Mark / ISO 22000 Certified
  - RSB Standardization Mark / RSB S-Mark Certified
  - Learn About Quality links to the detailed certification block on Product.
- Product: added a detailed Certified Quality & Food Safety block after Product Details.
  - ISO 22000: standard and certificate number
  - RSB S-Mark: standard and certificate number
- Home Our Story collage: replaced the top-right warehouse image with the selected brightened dryer/equipment photo.
- Added certification assets under `public/assets/`.

## Deployment
Use the same Cloudflare deployment workflow as the prior version. The site remains rooted in `public/` and uses `src/index.js` for the enquiry API.
