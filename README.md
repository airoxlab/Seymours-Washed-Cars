# Seymour's Washed Cars: sample site

A one-page sample website for **Seymour's Washed Cars**, Devin Seymour's car washing and detailing business in Woodsfield, Ohio. Phone and text: (740) 228-1451.

Live URL: https://seymours-washed-cars.apps.airoxlab.com/

## What's here

- `index.html`: the whole site in one file (inline CSS and JS, Google Fonts Krona One + Plus Jakarta Sans). Mobile-first and dark-mode aware, with a sticky Call/Text bar on phones. Sections: hero, at-a-glance strip, price list, before & after, about Devin, quote form, contact.
- The quote form opens the visitor's texting app with a message to (740) 228-1451 (name, phone, vehicle, service, preferred day, notes). If the texting app doesn't open, it shows the message to copy, plus an email option.
- `img/`: WebP photos, the logo card, and `og.jpg` (1200x630 share image).
- Sendra tracking: the tracker script, `data-section` / `data-track` names, and a `Quote request sent · <service>` event on the form.

## Sources

Everything comes from the business's own Facebook page: https://www.facebook.com/people/Seymours-Washed-Cars/100095180123449/

- Owner name, the price list (sedans $30–$40, SUVs and trucks $45–$50), category, phone and email: the page's Intro and About sections.
- Photos: Devin's own Ford Focus and Ford F-150 posts (March 2026) and his logo card. No stock photos.
- No reviews exist yet on Facebook, and there's no Google listing, so the site shows no reviews or ratings. Hours aren't public, so none are shown. The site shows the town only, no street address.

## Deploy

Static files only. Upload the folder to any static host (GitHub Pages, Netlify, nginx) with `index.html` at the root. No build step. Canonical, Open Graph and JSON-LD already point at the live URL above.
