# HearthPaws — GitHub Pages storefront

The HearthPaws storefront served at **<https://chaeminleeandrew-blip.github.io/Hearthpaws/>**
(GitHub Pages, `gh-pages` branch, `/` root). One static page — `index.html` — plus `assets/`.
No build step, no CDN, no framework; PayPal does the checkout.

- **Brand:** HearthPaws — "Premium comfort for the pets who wait for you."
- **Range:** 44 products / 48 SKUs, every one sourced from **CJdropshipping** (`CJ6093490`).
- **Photography:** the supplier's own shot of the SKU that ships, 760 × 760 JPEG in `assets/`.
  The hero is a frame from the supplier's Haven Bed clip (`haven-grey-kittens-01.mp4`), cropped and
  darkened into a stage — the colourway is untouched.
- **Money:** USD. Free shipping at $50+, flat **$4.95** below it. All sales final — no returns or
  refunds. No reviews are published until real ones exist ("Verified reviews — coming soon").

## Checkout

The cart posts a **PayPal Cart Upload** form to `https://www.paypal.com/cgi-bin/webscr`
(`cmd=_cart`, `business=chaeminleeandrew@gmail.com`, `currency_code=USD`,
`handling_cart` = $4.95 under $50, return `?checkout=success` / `?checkout=cancel`).
Each line's `item_number` is the **CJ SKU**, so a paid order maps straight into a CJ order:

```
PayPal order → cart lines (item_number = CJ SKU) → CJ order → pay with the saved card → tracking to the buyer
```

Ships to the **US, Canada, UK, Japan, Australia, Singapore and South Korea**, chosen in the cart's
*Deliver to* select (the code travels to PayPal in `custom`). The Haven Bed is blocked for South
Korea in `NOT_IN = { KR: ["bed"] }` — the checkout button disables while that line is in the cart.

## Prices

Prices live in two places that must stay in step:

1. the **`CATALOG`** object at the top of the `<script>` block — what the cart and PayPal use;
2. the **static card markup** — what the page shows, and what the variant `<select>` updates.

Both come from the same table, so a price change is a two-line edit per SKU plus its
`<option>`. The rule in force (set 2026-12-03) is a **15–20% net margin** on every variant
(net = retail × 0.971 − $0.30 PayPal − landed cost); the full price/cost table is
`pet-store/README.md` §1 in the workspace. Today the spread is 15.6–19.4%, with Stillwater
Fountain (13.1%) and SteamGroom white (14.4%) held at the owner's request after CJ's 2026-12-07
freight rise.

## Editing

- Everything visible lives in `index.html`: copy, sections, styles in one `<style>` block, one IIFE
  in `<script>`.
- **Cart storage:** `localStorage` key `hearthpaws-cart-v5` (bump it whenever the SKU list changes).
- **Country choice:** `hearthpaws-country-v2`.
- **Free-shipping threshold:** `var FREE_SHIP = 50;` · **flat rate:** `var SHIP_FEE = 4.95;`
- **Contact address on the page:** `chaeminleeandrew@gmail.com` (the inbox the owner actually reads).
- **Analytics:** GoatCounter (`hearthpaws.goatcounter.com`), cookie-free, no personal data.

## Page map

| Section | Anchor | What it holds |
|---|---|---|
| Notice bar + header | — | orange marquee, transparent over the hero, solid on scroll |
| Hero | `#top` | headline, "Shop Best Sellers" / "Shop by Category" |
| Welcome | — | one-stop-store intro and the three shipping facts |
| Shop By Categories | `#categories` | 4 photo cards that filter the catalogue |
| Our Best Sellers | `#shop` | 45 cards, 8 shown first, chips, "View all products" |
| 100% Quality | `#quality` | support promise + The Haven Bed add-to-cart card |
| Pets Toys & Accessories | `#toys` | 30 cards, 8 shown first |
| Grooming & Hydration | `#grooming` | 11 cards, 8 shown first |
| Marquee | — | "Trusted care for your furry companions" |
| Reviews | `#reviews` | "Verified reviews — coming soon" |
| About / FAQs | `#about` `#faqs` | honest copy, 8 answers |
| Trust badges | `#service` | shipping, service, PayPal, all sales final |
| Footer | — | customer care, policies (modals), PayPal badge |

## Related

- **Shopify store (main):** <https://hearthpaws.myshopify.com/> — same range and prices.
- **<https://hearthpaws.github.io/>** carries the older, pre-2026-12-13 build of this page.
- Publishing: commit to `gh-pages` and Pages rebuilds; check with
  `gh api repos/chaeminleeandrew-blip/Hearthpaws/pages/builds/latest`.
