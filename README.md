# Wirebird Coaching: coming soon page

A single static page for wirebirdcoaching.com to use until the full site launches.
No build step and no dependencies. It's plain HTML and CSS, and fonts load from Google Fonts.

## What's here

| File | What it is |
|---|---|
| `index.html` | The page: logo, "coming soon", tagline, a short about, the three offerings, and a **Learn more** button |
| `styles.css` | Styles, using the same colours and fonts as the main site |
| `assets/staircase-*.jpg` | The photo (shown in the site's warm black-and-white treatment) |
| `assets/og-image.jpg` | The 1200×630 preview image shown when the link is shared |
| `favicon*`, `apple-touch-icon.png` | The bird icon, same as the main site |

**Learn more** opens the visitor's email app with a message to Leah, with the subject and
a first line already filled in. To change the address, search `index.html` for `mailto:`.

## Preview locally

```sh
cd ~/wirebird-coming-soon
python3 -m http.server 4180
```

Then open http://localhost:4180.

## Publish

Any static host works. Upload this folder as-is:

- **Netlify** or **Cloudflare Pages**: drag the folder into a new site, or connect the repo
  (no build command; the publish directory is the repo root).
- **GitHub Pages**: push the repo, then turn on Pages for the `main` branch at the root.

Point wirebirdcoaching.com at the host. When the full site is ready, deploy that in its
place; the full site lives in `~/counted-coaching`.

## Notes

- The share preview uses absolute URLs on `https://wirebirdcoaching.com`, so it shows
  correctly once the page is live on that domain.
- Motion (the bird line drawing in, the pulsing marker) is switched off for visitors who
  have asked their device to reduce motion.
