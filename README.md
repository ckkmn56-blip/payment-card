# Amazon Bank · Payment Card Generator

Two-page static site deployed on Render.

## Pages

| Page | Purpose |
|---|---|
| `admin.html` | Generate a payment card preview — enter amount + currency, get a short link and preview button |
| `preview.html` | The shareable card. Accepts `?a=AMOUNT&c=CURRENCY&id=CODE` |

## Deploy on Render

- **Type:** Static Site
- **Build Command:** *(leave empty)*
- **Publish Directory:** `.`

## URLs after deploy

- `https://<your-app>.onrender.com/admin.html`
- `https://<your-app>.onrender.com/preview.html?a=3250.00&c=$&id=ABC123XY`

## Local preview

Just open `admin.html` in a browser — the preview button will open `preview.html` with query params.
