# Regime Dashboard

A single-file HTML dashboard showing live crypto market regime data. No build tools, no dependencies — just open in a browser.

![Dark themed dashboard showing regime status, BTC/ETH prices, and Fear & Greed index](https://getregime.com/api/v1/market/regime)

## Quick Start

```bash
# Just open it
open index.html
# Or serve it
npx serve .
```

## What It Shows

- **Current regime** (Bull/Bear/Chop) with color-coded badge
- **Confidence score** — how strong the regime classification is
- **Signal breakdown** — bullish vs bearish vs neutral signal count
- **BTC & ETH prices** with 24h change
- **Fear & Greed Index** — market sentiment gauge
- Auto-refreshes every 60 seconds

## Data Source

All data comes from the [Regime API](https://getregime.com) public endpoints (free, no auth needed):

```
GET https://getregime.com/api/v1/market/regime
GET https://getregime.com/api/v1/market/overview
```

## Customization

It's a single HTML file — fork it and make it yours. Add more endpoints:
- `/api/v1/market/assets` — top 20 crypto assets with price, volume, funding rate
- `/api/v1/intelligence/brief` — full intelligence synthesis (Pro tier)
- `/api/v1/signals/all` — strategy signals from live candle analysis (Pro tier)

## Regime API

- **Free**: 30 req/min, regime + overview + assets
- **Pro** ($99/mo): Real-time, signals, intelligence, alerts
- **Docs**: [getregime.com/quickstart](https://getregime.com/quickstart)

## License

MIT
