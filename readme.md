# XAUUSD Price Predictor

Single-file live gold (XAU/USD) technical analysis dashboard. Published with GitHub Pages from `index.html`.

## Data
- Live spot: `api.gold-api.com` (keyless, 30s refresh)
- Candles + fallback quote: Twelve Data `XAU/USD` (free Basic key embedded in the page)

## Update the API key
Open `index.html`, find `var API_KEY = "..."` near the top of the script, and replace it with a fresh [Twelve Data](https://twelvedata.com/pricing) key. Commit to redeploy.

The key is visible in the public page source. Use a dedicated free key and monitor its 8 requests/minute, 800/day quota.
