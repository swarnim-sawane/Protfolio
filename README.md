# Swarnim Sawane — portfolio

Live at [swarnim-sawane.vercel.app](https://swarnim-sawane.vercel.app/).

A single-page site built from a field of glowing digits. The digits form my name, scatter away from the cursor, and rebuild into one shape per project as you scroll: HAR Analyzer, Ahed, MAVX, Nakshatra, the Sunil A. Sawane gallery, my prototypes, and my music.

## How it's built

- One self-contained `index.html`: HTML, CSS and a canvas renderer in plain JavaScript, no framework and no build step.
- Fonts from Google Fonts (Space Grotesk, JetBrains Mono).
- `vercel.json` tells Vercel to serve the folder as a static site.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```
