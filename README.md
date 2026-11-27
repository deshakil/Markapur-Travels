# Markapur Travels website

Static site, no build step. Hosted on Vercel at https://www.markapurtravels.com (auto-deploys from the `main` branch).

## Before going live
1. Open `index.html`, find `var CONFIG` near the bottom and set:
   - `brand`  : the business name
   - `phone`, `phone2`, `email` : contact details (phone numbers with country code, digits only)
   - `ratePerKm` : per-km rates if you want them shown (leave `null` for "Rate on request")
   - Photos: vehicle photos live in `images/` (`dzire.jpg`, `crysta.jpg`, `toofan.jpg`, `traveller.jpg`, `urbania.jpg`); replace a file to change a photo (landscape, about 1200x750). The site picks them up automatically
   - `routes` : check the distances and add or remove destinations
2. Replace `https://www.markapurtravels.com` with the real address in `index.html`, `robots.txt` and `sitemap.xml`.
3. If the business name changes, also update the `<title>`, meta description and the two JSON-LD blocks at the top of `index.html`.

## Deploy
Push to `main`. Vercel redeploys automatically.

Booking enquiries open in WhatsApp with the trip details filled in.
