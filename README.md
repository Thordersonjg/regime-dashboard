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

## Regime API tiers

| Tier | Rate limit | What you get | Price |
|------|-----------|--------------|-------|
| **Free** | 10 req/min | Regime + market overview + BTC/ETH snapshots (15-min delayed). No card. | $0 |
| **Pro** | 120 req/min | Real-time, all 20+ assets, strategy signals, intelligence briefs, regime-shift webhooks | $49/mo |
| **Institutional** | 1000 req/min | Everything in Pro + historical data + priority support | $149/mo |

**Get a free API key** (no card): [getregime.com](https://getregime.com) · Docs: [getregime.com/quickstart](https://getregime.com/quickstart) · npm: `npm install getregime`

Running Freqtrade? [**freqtrade-regime-filter**](https://github.com/Thordersonjg/freqtrade-regime-filter) emails you a free auto-provisioned key plus a drop-in strategy.

## Regime open-source toolkit

- [freqtrade-regime-filter](https://github.com/Thordersonjg/freqtrade-regime-filter) — drop-in Freqtrade entry gate (free key auto-provisioned)
- [regime-trading-bot](https://github.com/Thordersonjg/regime-trading-bot) — Python position-sizing bot
- [regime-dashboard](https://github.com/Thordersonjg/regime-dashboard) — single-file live HTML dashboard
- [regime-webhook-alerts](https://github.com/Thordersonjg/regime-webhook-alerts) — forward regime-change alerts to Slack/Discord

⭐ Star whichever helps — it points more traders here.

## License

MIT
