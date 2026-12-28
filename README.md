# Laundrowash website

A refreshed website for **Laundrowash**, the family-owned laundry, ironing and dry-cleaning business at 31 Waples Road, Unanderra NSW (owner: Keith Somerville).

It's a fast, mobile-first static site: plain HTML, CSS and a small amount of JavaScript. There's no build step, no framework and no plugins to update, so it can be hosted anywhere.

## Pages

| URL | Page |
|-----|------|
| `/` | Home |
| `/domestic/` | Residential laundry and prices (drop-off only) |
| `/commercial/` | Commercial laundry, plus the quote form for commercial and industrial |
| `/industrial/` | Industrial workwear (mines, civil, diesel workshops) |
| `/about-us/` | About Laundrowash and Keith |
| `/contact/` | Phone, email, address, opening hours, map (no form) |
| `/privacy-policy/`, `/terms-conditions/` | Rewritten in plain English |
| `/404.html` | Friendly "page not found" |

The main URLs match the old WordPress site, so existing Google rankings and links carry over. `.htaccess` redirects the old theme demo pages (`/home-2/`, `/shop/`, `/team-one/`, etc.).

## Preview locally

```bash
npx serve .          # then open http://localhost:3000
# or
python3 -m http.server 8080
```

The pages use root-relative paths (`/assets/...`), so preview through a local server rather than by double-clicking the HTML files.

## Deploying

**Same host as now (SiteGround / cPanel):** back up the current WordPress site first, then upload the contents of this folder to `public_html`. The included `.htaccess` handles HTTPS/www, redirects, caching, compression and the 404 page.

**Netlify / Vercel / Cloudflare Pages:** connect the repo with no build command, and set the publish directory to `/`.

## Things to update

### Contact form
Out of the box, the form opens the visitor's email app with everything filled in, so it works with no backend. To have enquiries arrive straight in your inbox instead:

1. Create a free form at [Formspree](https://formspree.io) (or similar) that sends to `info@laundrowash.com.au`.
2. In `contact/index.html`, add the endpoint to the form: `<form data-enquiry data-endpoint="https://formspree.io/f/XXXXXXX" …>`

The script then submits in the background and shows a thank-you message.

### Opening hours
Hours appear in a few places. If they change, update all of them:
- `assets/js/main.js` → the `HOURS` object (drives the "Open now until…" line and the bold row for today)
- The hours tables (`<table class="hours">`) on Home and Contact
- The footer hours (`<dl class="footer-hours">`) and the `openingHoursSpecification` in the JSON-LD `<script>` near the top of each page

### Photos
The site uses three real photos from the previous Laundrowash website (`assets/img/photos/`). See **[IMAGES.md](IMAGES.md)** for the new shots that would help most.

### Phone, email, address
Search and replace across all `.html` files: `(02) 4272 4433` / `+61242724433`, `info@laundrowash.com.au`, `31 Waples Road`.

## To confirm with Keith before launch

- [ ] **Opening hours.** Taken from the footer of the current website: Mon & Wed–Fri 8–5, Tue 8–12, Sat 8–12, Sundays and public holidays closed. Directory listings say Saturday closes at 2pm, so please confirm.
- [ ] **Prices.** Ironing baskets from $30; hand ironing from $3.50/item (min. 10; the old site listed this price as including pickup and delivery, so check it for drop-off); doonas $15 / $20 / $25 / $30 plus $5 for an underlay. Also any prices to add for wash & fold and dry cleaning.
- [ ] **Pickup & delivery.** The site says it's for commercial and industrial customers only; residential is drop-off only. Conditions apply. Which suburbs are covered?
- [ ] **"25+ years" / "family-owned".** Carried over from the old site's wording.
- [ ] **KeiraPC mention** on the About page. Keep or remove?
- [ ] **Reviews.** The badge's stars are filled to the real Google rating (4.6 from 33 reviews, checked 28 December 2026) and links to the listing; update the numbers now and then. The four quotes and their five stars come from the old website. They are not marked as Google reviews because we could not confirm that.
- [ ] **Photos.** The van and machines photos are several years old. Are they still accurate?
- [ ] **Parking.** Left off the site because we could not confirm it.
- [ ] **Terms & privacy.** Rewritten in plain English; check the 48-hour claims window and 90-day uncollected items period.
- [ ] **Logo.** Traced from a small JPG on the current site. Swap in the original artwork if Keith has it (`assets/img/logo.svg` and `logo-white.svg`).

## Design notes

- **Real business first.** The logo is traced from the shop's own logo, the blue comes from it, and the photos are Laundrowash's own van and machines.
- **Every section has its own background** (photo, white, navy, pale blue, yellow) so it's obvious where one ends and the next begins. The footer is pale blue under a white section, and white (`site-footer--white`) under a yellow one.
- **Commercial first.** Commercial contracts are the main goal, so Commercial leads the menu, the home page boxes and the quote form.
- **Open sign** (home and contact) shows a green light when open and amber when closed, using Wollongong time.
- **Reviews** move along every 6 seconds, wait while someone points at them, and can be swiped (`main.js`).
- **Service pictures** are drawn for this site in the van's colours (`assets/img/services/`, `assets/img/trades/`).
- **Plain wording.** Short sentences, no label lines above headings, no slogans. If a line doesn't tell a customer something useful, leave it out.
- **One typeface** (Figtree) and **one main colour** (`#0a237a`), with pale blue and yellow in support.
- **Prices sit next to services**, and only where there is a real price.
- On phones, Call us and Business quote stay at the bottom of the screen. The home, residential and contact pages show Directions instead, because quotes are only for businesses.

Reference sites reviewed: Celsious (New York), Mulberrys (US), Rinse (US), BLANC (London), The Laundry Lady (Australia) and City Central Laundry (Wollongong).
