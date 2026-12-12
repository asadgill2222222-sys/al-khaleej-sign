# Al Khaleej Sign

This static website presents the shop signs, acrylic work and Arabic and English lettering offered by Al Khaleej Sign in Madhab, Fujairah.

## Pages

| Page | File |
| --- | --- |
| Home | `index.html` |
| Services | `services.html` |
| Shop signs | `services/shop-signs.html` |
| Acrylic work | `services/acrylic-work.html` |
| Arabic & English lettering | `services/lettering.html` |
| How a sign is made | `how-a-sign-is-made.html` |
| Choosing your lettering | `choosing-your-lettering.html` |
| Workshop notes | `workshop-notes.html` |
| About | `about.html` |
| FAQ & booking | `faq.html` |
| Contact | `contact.html` |

## Deploy on Vercel

Import the repository with the root directory set to `.` and the framework preset set to **Other**. Leave the install and build commands blank. Vercel serves the files directly from `.` using `vercel.json`. No build or runtime dependencies are required.

The site origin is `https://al-khaleej-sign.vercel.app`. The home canonical URL uses `/` and all other pages retain their `.html` paths. Missing URLs use `404.html` at any depth. That page has a `noindex` directive and stays out of `sitemap.xml`.

To switch domains, run the following command with the new HTTP or HTTPS origin, then redeploy.

```sh
node scripts/set-site-url.mjs https://real-domain
```

The script reads the current origin from the canonical link in `index.html`. It updates absolute URLs in the root and service pages, including `404.html`, as well as the sitemap, `robots.txt` and this file. Running it again with the same origin leaves every file untouched.

## Loading policy

- Use local responsive WebP images with descriptive alt text, `srcset`, `sizes`, `width` and `height`. Keep the hero image and its matching preload at `fetchpriority="high"`. The home page selects the mobile or wide photo by viewport width.
- Use `loading="lazy"` and `decoding="async"` below the hero.
- Keep fonts self-hosted in WOFF2 format with `font-display: swap` in `site.css`. Preload the three fonts visible above the fold. Cinzel draws the wordmark and headings, Lato sets the menu and body text, and Changa renders the Arabic name in the header.
- Load the single stylesheet and defer `site.js`.

## Contact and images

The owner still needs to confirm **055 816 4020** for WhatsApp. The Google rating was not read live, so the closing section only links to “Read our reviews on Google”. No star rating appears on the site.

The images are “Style inspiration”. They illustrate possible signs and lettering styles and do not represent the client’s own work.

## Local verification

Use Node.js, Chrome, Hallmark and the local QA dependencies in `qa/node_modules`. The image checks also use Python 3, Pillow and NumPy. Run these commands from the repository root.

```sh
node qa/sloplint.mjs
node qa/check.mjs
node qa/hero-contrast.mjs
node qa/hero-brightness.mjs
python3 qa/contrast.py
node qa/lh.mjs
```

Each browser check manages its own local server. Lighthouse records the 11 mobile results in `lighthouse/` and `lighthouse-summary.md`. The deployment excludes the QA tools, reports and documentation.
