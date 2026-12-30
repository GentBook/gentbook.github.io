# GentBook

**Style Photo Sets & Visual Lookbook.**

A single-file, light editorial photo index that gathers style photo sets — outfits, footwear and beauty details — into one responsive cover wall. No build step, no framework, no dependencies — open `index.html` and it works.

## Files

- `index.html` — complete page: semantic HTML, inline CSS, inline JavaScript, and sample data.
- `assets/posts/` — grouped local photo sets used by the Style gallery cards.
- `README.md` — this guide.

## Editing content

Open `index.html` and find the JSON block near the bottom:

```html
<script type="application/json" id="content-data">
```

Each card uses these fields:

| Field | Required | Description |
| --- | --- | --- |
| `title` | optional | Internal title used for gallery caption and email context; not displayed on cards. Email inquiries still include the automatic item code when no title is set |
| `category` | yes | `accents` / `style` / `gear` / `goods` |
| `code` | no | Non-sequential three-character ID, letter + two digits (e.g. `S42`); auto-generated when omitted |
| `cover` | optional | Cover image URL, cropped uniformly to 1:1; defaults to the first image |
| `tags` | yes | Array of 3-5 short labels shown with the auto-generated card number (in CSV, separate with `|`) |
| `gear_url` | no | Affiliate or featured-item URL; Amazon product link shows **View at Amazon**, non-Amazon link shows the featured-item button |
| `amazon_url` / `asin` | no | Optional direct Amazon product URL or 10-character ASIN; when present, shows **View at Amazon** |
| `images` | yes | Array of photo URLs; every card opens a full-screen gallery |
| `price` | no | Optional listed price; if present, the email asks for details / purchase link; if empty, it asks for details / purchase price |
| `email_subject` | no | Optional custom email subject; leave empty to generate it automatically |

Add a new object to the array, save, and refresh the page. The top navigation filters are **All · Accents · Style · Gear · Goods** (slugs `all` / `accents` / `style` / `gear` / `goods`). Legacy category names and URL parameters (`style & accessories`, `daily essentials`, `sports gear`, `socks`, `affiliate`, `cart`, `inquiry`, `?category=...`, `?cat=...`, `?utm_campaign=...`) are mapped to the new slugs automatically. Each card gets a non-sequential three-character code — category letter plus two digits (for example `S42`) — and shows that code plus 3-5 tags; titles are not shown on cards. Set `code` explicitly in the data to control it, or omit it and a stable non-sequential code is generated automatically. The code is also included automatically in email inquiries, so a title is optional. Affiliate cards show a **Search Amazon (opens in a new tab) ↗** button built from the item's title/tags, or **View at Amazon (opens in a new tab) ↗** when `amazon_url`, `asin`, or an Amazon product `gear_url` is set. A non-Amazon `gear_url` keeps the restrained `Featured Item` / `View Look` button.

For photo sets, put the files under `assets/posts/<group>/` and add both `cover` and the full `images` array. In a CSV/Google Sheets row, separate multiple image URLs with `|` (pipe). Every card opens an in-page lightbox with previous/next navigation.

The current included photo groups cover the new categories:

- Accents: leg warmers, crew/ankle/garter socks, tights and leg-focused looks
- Style: men's tailoring, outerwear and outfit sets
- Gear: table tennis blades/rubber, badminton racket, plus future watches and watch accessories
- Goods: perfume, lipstick/beauty, razor/grooming and car goods

### Order support and contact address

The old email **Inquire** button has been removed now that priced cards use the cart and PayPal checkout. For order questions, shipping changes, full photo packs or submissions, contact the address in `CONFIG.contactEmail` (shown at the bottom of `index.html`).

```js
const CONFIG = {
  contactEmail: "support@acebase.cc", // Contact inbox
  jsonUrl: "",
  csvUrl: "",
  currency: "USD",
  paypalClientId: "test" // Replace with your PayPal Live Client ID for real payments
};
```

### Shopping cart and PayPal checkout

Cards with a `price` show an **Add to Cart** button. The cart is stored locally in `localStorage` (`gentbook_cart_v1`) and opens a right-side drawer with quantity controls, item removal and a live subtotal. Clicking **Cart** in the header reopens it at any time.

The drawer also includes a **Shipping address** form: Full name, Street address, City, State / Province, Postcode, Country, Phone and optional Order note. Name, address, city, postcode, country and phone are required before PayPal checkout can proceed. The form is saved in `localStorage` (`gentbook_shipping_v1`) so returning visitors do not need to retype it.

Shipping is a flat **$8**, and free when the merchandise subtotal is over **$100**. Both values are configurable in `CONFIG` (`shippingFee: 8`, `freeShippingThreshold: 100`). The cart shows Subtotal, Shipping and Total, and PayPal charges the grand total.

Checkout uses PayPal Smart Buttons loaded from the official PayPal JS SDK. `CONFIG.paypalClientId` is currently set to `"test"` (PayPal's test/demo client ID) so the flow can be tried end to end; replace it with your **PayPal Live Client ID** (PayPal Developer → Live → App → Client ID) before accepting real payments. The currency is controlled by `CONFIG.currency` (`"USD"` by default).

The PayPal button charges the cart grand total (subtotal + shipping; import duties are confirmed separately) and validates the shipping form — including phone — before opening PayPal. Payment is captured client-side via `actions.order.capture()` — there is no backend server. After a successful payment the cart clears and the drawer shows the PayPal order ID, amount paid, payer name, shipping address and order note, plus an **Email order details** button that pre-fills the merchant email with the order, items, shipping address, note and subtotal/shipping/total breakdown. Orders are not automatically fulfilled; keep the PayPal receipt and follow up by email if needed.

### Using Google Sheets (CSV) or external JSON

The page also supports a remote data source. In the same `CONFIG` block above, set:

```js
const CONFIG = {
  contactEmail: "support@acebase.cc",
  jsonUrl: "", // e.g. "data/items.json"
  csvUrl: ""   // e.g. Google Sheets published CSV URL
};
```

For Google Sheets:

1. Make a sheet with the header row `title,category,code,cover,tags,gear_url,images,price,email_subject`.
2. Fill one row per card. Optional direct Amazon product columns can be added as `amazon_url` or `asin`.
3. Choose **File → Share → Publish to web**, select the sheet and **CSV**, then publish.
4. Paste the published CSV URL into `CONFIG.csvUrl`.

The script fetches the CSV or JSON first and falls back to the inline data if the request fails.

## UTM tracking

The page reads `utm_source` and `utm_campaign` from the URL and stores them as `data-utm-source` / `data-utm-campaign` on `<html>` for analytics.

- `?utm_source=yt&utm_campaign=style` → opens on **Style** (legacy campaign names such as `daily`, `sports`, `lookbook` are mapped too)

`lookbook` and `visual` are also accepted as campaign aliases.

## Owner delete controls (Admin)

Delete buttons are not rendered for normal visitors. They are created only after you unlock owner tools with a GitHub token that has write access to the repository.

1. Create a **fine-grained GitHub personal access token** for the `GentBook/gentbook.github.io` repository with **Contents: Read and write** permission.
2. Open the site, click **Admin** in the top-right corner, paste the token and choose **Verify & unlock**.
3. **Delete** buttons appear on the cards. Clicking Delete asks for confirmation, removes the matching `code` entry from the `content-data` JSON in `index.html` through the GitHub Contents API, commits to `main`, and lets GitHub Pages republish.
4. The token is stored only in that browser's `localStorage`. Use **Clear token & lock** to remove it.

The repository and branch are configured in `CONFIG` inside `index.html` (`adminRepo` and `adminBranch`). Because the site is static, the token is the real security boundary: GitHub rejects any update request without a valid write token; never commit a token to the repository or use a broad-scope token.

## Cloudflare Web Analytics

The Cloudflare Web Analytics beacon is installed in `<head>`. If you rotate the token, update the `data-cf-beacon` value in `index.html`.

## Publish to GitHub Pages

1. Create a public GitHub repository (for example `gentbook`).
2. Upload `index.html` and `README.md` to the `main` branch, or push them with Git.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for the Pages workflow to finish; the site appears at `https://<username>.github.io/<repository>/`.
6. Optional: add a custom domain under **Settings → Pages → Custom domain**.

Because everything is in `index.html`, any static host (GitHub Pages, Cloudflare Pages, Netlify, Vercel, or object storage) can serve it as-is.

## Local preview

```bash
python -m http.server 8080
# then open http://localhost:8080/
```

Or simply double-click `index.html`.
