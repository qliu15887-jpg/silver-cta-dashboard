# Silver CTA Dashboard

Responsive static dashboard for desktop and mobile.

## Data sources

- XAG/USD spot reference: Gold API (`api.gold-api.com`), refreshed about every 30 seconds.
- COMEX continuous silver futures (`SI=F`) candles: Yahoo Finance chart endpoint through `cors.dev` so GitHub Pages can request the data from a browser.
- Spot and futures prices are shown separately because the two can differ.
- The dashboard does not include futures open interest or trade execution.

## Publish

Push the contents of this folder to the `main` branch of a public GitHub repository, then set **Settings → Pages → Deploy from a branch → main / root**.
