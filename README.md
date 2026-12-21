# GentBook

**Watches, Auto & Visual Lookbook.**

A single-file, dark editorial photo index that gathers photo sets from watches, auto, style and lure fishing collections into one responsive cover wall. No build step, no framework, no dependencies — open `index.html` and it works.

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
| `category` | yes | `watches`, `auto`, `style`, or `lure` |
| `code` | no | Non-sequential three-character ID, letter + two digits (e.g. `W37`); auto-generated when omitted |
| `cover` | optional | Cover image URL, cropped uniformly to 4:5; defaults to the first image |
| `tags` | yes | Array of 3-5 short labels shown with the auto-generated card number (in CSV, separate with `|`) |
| `gear_url` | no | Affiliate or featured-item URL; leave empty to hide the button |
| `images` | yes | Array of photo URLs; every card opens a full-screen gallery |
| `price` | no | Optional listed price; if present, the email asks for details / purchase link; if empty, it asks for details / purchase price |
| `email_subject` | no | Optional custom email subject; leave empty to generate it automatically |

Add a new object to the array, save, and refresh the page. Each card gets a non-sequential three-character code — category letter plus two digits (for example `W37`, `A52`, `S42`) — and shows that code plus 3-5 tags; titles are not shown on cards. Set `code` explicitly in the data to control it, or omit it and a stable non-sequential code is generated automatically. The code is also included automatically in email inquiries, so a title is optional. A card with `gear_url` set shows a restrained `Featured Item` or `View Look` button; an empty `gear_url` renders no button.

For photo sets, put the files under `assets/posts/<group>/` and add both `cover` and the full `images` array. In a CSV/Google Sheets row, separate multiple image URLs with `|` (pipe). Every card opens an in-page lightbox with previous/next navigation.

The current included photo groups are:

- Watches: `watchmaking-story/` (11), `veritas-enamel/` (9), `megatron-digital/` (3), `gumi-kollok/` (10), plus 9 new `watch-*` groups (69 photos: Patek Philippe, A. Lange & Sohne, Longines, Vacheron Constantin, Seiko and independent watches)
- Auto: `forged-wheel-spotlight/` (5), `forged-wheel-showcase/` (5), `forged-wheel-details/` (5), `gloss-black-forged-wheels/` (17)
- Style: `outdoor-spring/` (5), `autumn-commute/` (4), `playful-maid/` (4), `milk-white-ride/` (6), `field-portrait/` (4), plus 13 new `style-*` groups (89 photos: lipstick swatches, heels, flats and loafers)
- Lure: 33 groups (193 photos) — `lure-*` folders, JACKSEEWORKS custom painted fishing reels
- Lure: 33 groups (193 photos) — `lure-*` folders, JACKSEEWORKS custom painted fishing reels

### Email inquiries and contact address

Every card has an **Inquire** button. It opens a lightweight email panel and triggers `mailto:` with the item code (e.g. `W37` / `A52` / `S42`), optional title, category, page anchor link, and an inquiry message prefilled:

- With a listed `price`: `Details / Purchase Link` — asking for details and the purchase link.
- Without a price: `Details / Price` — asking for details and the purchase price.

The panel also offers individual copy buttons, a copy-all button, and an **Open Mail App** retry button for browsers without a mail client.

Set the real inbox in the script at the bottom of `index.html`:

```js
const CONFIG = {
  contactEmail: "support@acebase.cc", // Contact inbox
  jsonUrl: "",
  csvUrl: ""
};
```

There is no cart, payment gateway, or automatic delivery: all details, pricing, and photo-pack delivery are confirmed by email reply before settlement.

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
2. Fill one row per card.
3. Choose **File → Share → Publish to web**, select the sheet and **CSV**, then publish.
4. Paste the published CSV URL into `CONFIG.csvUrl`.

The script fetches the CSV or JSON first and falls back to the inline data if the request fails.

## UTM tracking

The page reads `utm_source` and `utm_campaign` from the URL and stores them as `data-utm-source` / `data-utm-campaign` on `<html>` for analytics.

- `?utm_source=yt&utm_campaign=watches` → opens on **Watches**
- `?utm_source=yt&utm_campaign=auto` → opens on **Auto**
- `?utm_source=yt&utm_campaign=style` → opens on **Style**
- `?utm_source=yt&utm_campaign=lure` → opens on **Lure**
- `?utm_source=yt&utm_campaign=lure` → opens on **Lure**
- Unknown or missing `utm_campaign` → **All**

`watch`, `cars`, `lookbook`, `visual`, `fishing` and `reels` are also accepted as campaign aliases.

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
