# GentBook

**Watches, Auto & Visual Lookbook.**

A single-file, dark editorial index that gathers films from three YouTube channels into one responsive cover wall. No build step, no framework, no dependencies — open `index.html` and it works.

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
| `title` | yes | Card title |
| `category` | yes | `watches`, `auto`, or `style` |
| `cover` | recommended | Cover image URL, cropped uniformly to 4:5 |
| `youtube_url` | yes | Original YouTube URL; opens in a new tab |
| `tag` | no | Short brand/style label shown on the cover |
| `gear_url` | no | Affiliate or featured-item URL; leave empty to hide the button |
| `images` | no | Array of photo URLs; when present and `youtube_url` is empty, the card opens a full-screen gallery |
| `inquiry_type` | no | Default inquiry focus: `both` (default), `detail`, or `pack` |
| `email_subject` | no | Optional custom email subject; leave empty to generate it from the item and inquiry type |

Add a new object to the array, save, and refresh the page. A card with `gear_url` set shows a restrained `Featured Item` or `View Look` button; an empty `gear_url` renders no button.

For grouped photo sets, put the files under `assets/posts/<group>/` and add both `cover` and the full `images` array. In a CSV/Google Sheets row, separate multiple image URLs with `|` (pipe). Photo cards open an in-page lightbox with previous/next navigation.

The current included photo groups are:

- `outdoor-spring/` — 5 photos, 户外松弛感穿搭
- `autumn-commute/` — 4 photos, 秋天温柔系穿搭
- `playful-maid/` — 4 photos, 调皮小女仆
- `milk-white-ride/` — 6 photos, 嘿，赶紧上车，要出发了

### Email inquiries and contact address

Every card has an **Inquire / Pack** button. It opens a lightweight email panel and triggers `mailto:` with the item title, category, page anchor link, and the selected inquiry type (`Details / Price` or `Photo Pack`) prefilled. The panel also offers individual copy buttons, a copy-all button, and an **Open Mail App** retry button for browsers without a mail client.

Set the real inbox in the script at the bottom of `index.html`:

```js
const CONFIG = {
  contactEmail: "contact@gentbook.example", // ← replace with your real inbox
  jsonUrl: "",
  csvUrl: ""
};
```

There is no cart, payment gateway, or automatic delivery: all details, pricing, and photo-pack delivery are confirmed by email reply before settlement.

### Using Google Sheets (CSV) or external JSON

The page also supports a remote data source. In the same `CONFIG` block above, set:

```js
const CONFIG = {
  contactEmail: "contact@gentbook.example",
  jsonUrl: "", // e.g. "data/items.json"
  csvUrl: ""   // e.g. Google Sheets published CSV URL
};
```

For Google Sheets:

1. Make a sheet with the header row `title,category,cover,youtube_url,tag,gear_url,images`.
2. Fill one row per card.
3. Choose **File → Share → Publish to web**, select the sheet and **CSV**, then publish.
4. Paste the published CSV URL into `CONFIG.csvUrl`.

The script fetches the CSV or JSON first and falls back to the inline data if the request fails.

## UTM tracking

The page reads `utm_source` and `utm_campaign` from the URL and stores them as `data-utm-source` / `data-utm-campaign` on `<html>` for analytics.

- `?utm_source=yt&utm_campaign=watches` → opens on **Watches**
- `?utm_source=yt&utm_campaign=auto` → opens on **Auto**
- `?utm_source=yt&utm_campaign=style` → opens on **Style**
- Unknown or missing `utm_campaign` → **All**

`watch`, `cars`, `lookbook` and `visual` are also accepted as campaign aliases.

## Cloudflare Web Analytics

Paste your Cloudflare Web Analytics token into the commented script inside `<head>` and uncomment it:

```html
<script defer src='https://static.cloudflareinsights.com/beacon.min.js' data-cf-beacon='{"token": "YOUR_TOKEN_HERE"}'></script>
```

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
