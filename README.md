# EXELENT Olymp 1-Minute Signal

A mobile-friendly installable PWA for calculating five technical confirmations from a user-imported CSV of completed candles.

## Important limitation
This package does **not** connect to Olymp Trade or its OTC feed. Olymp Trade OTC prices are not provided through a documented public feed in this app. It does not generate live signals unless you import valid candle data. It never places trades.

## Files
- `index.html` — dashboard and indicator calculations
- `manifest.webmanifest` — installable web app metadata
- `sw.js` — basic app-shell service worker

## CSV format
Header: `open,high,low,close,volume`
Use at least 60 completed candles, oldest first. Do not include a candle that is still forming.

## Deploy
Upload all three files to the root of a GitHub repository, then deploy that repository with Netlify. Open the public URL in Chrome and choose **Add to Home screen** / **Install app**.

## Confirmations
EMA 9/21, RSI 14, MACD 12/26/9, Stochastic 14/3, and a simplified directional-movement strength check. These are educational calculations, not guaranteed trading signals.
