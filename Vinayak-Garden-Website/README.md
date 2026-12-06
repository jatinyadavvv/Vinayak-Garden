# Vinayak Garden Website

A responsive, single-page promotional website for Vinayak Garden, Shikohabad, Uttar Pradesh.

## Files and folders

- `index.html` — main website
- `style.css` — layout, typography, responsive styling and animations
- `script.js` — mobile navigation, scroll reveals and photo lightbox
- `images/` — six supplied venue photographs, optimized as WebP
- `admin/index.html` — local editing notes (not a secure CMS)
- `data/business.json` — structured business information
- `.gitignore` — common local/editor exclusions

## Preview locally

1. Extract the ZIP.
2. Open `index.html` in Chrome, Edge or Firefox.
3. An internet connection is needed for Google Fonts, the embedded Google Map and WhatsApp links. The rest of the site and gallery are local.

For best local testing, use VS Code with the Live Server extension and open the project folder.

## Publish

Upload the contents of this folder to a static hosting service such as Cloudflare Pages, Netlify or GitHub Pages. Keep the `images` folder alongside `index.html`.

## Business details used

- Name: Vinayak Garden / विनायक गार्डन
- Address supplied from Google Maps: 4H76+W4J, near Balaji Temple, Shikohabad, Aronj, Uttar Pradesh 283135, India
- WhatsApp: +91 79825 41664
- Google Maps rating supplied by user: 3.6/5 from 18 reviews
- Google Maps hours supplied by user: Open 24 hours
- Coordinates from supplied Google Maps URL: 27.1148438, 78.5602555

The rating and hours are not displayed as promotional claims on the page because they can change. The map pin and directions use the supplied coordinates.

## Notes and limitations

- The venue photos in `images/` are the six photographs uploaded by the user.
- No owner name was supplied, so none is invented.
- The business listing's map category was `Park`; the site describes the venue using the banquet/garden context supplied by the user.
- Weddings, receptions, birthdays and family functions are presented as enquiry occasions, not as a claim that every associated service is included.
- No prices, capacity, catering, parking, room availability or package details are claimed.
- The `/admin` folder is an editing guide only. This package does not include login, database or online admin dashboard.
- Confirm the address/pin and WhatsApp number with the owner before publishing.
