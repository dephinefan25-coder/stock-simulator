# Holdbook · US stock paper portfolio

A front-end-only tool for simulating US stock positions. No real trading happens. The interface is available in English and Chinese, and you can switch language from the top bar or the settings menu.

**Live site:** https://dephinefan25-coder.github.io/stock-simulator/

## Features

- **Paper positions.** Enter a ticker, a buy date (any past day works), a share count and a fee. The buy price is filled in automatically from that day's close.
- **"If I sold now".** See live P/L, return, days held and annualized return, or try any hypothetical sell price.
- **Simulated sells** that record realized P/L.
- **Daily P/L history.** A cumulative P/L curve and a day-by-day table, back-filled from daily closes.
- **Candlestick charts** for every stock. They show MA5, MA20 and MA60, volume, and buy/sell and buy-price markers. Ranges go from 1 month to the full history, and you can look up any ticker.
- **Fundamentals:**
  - company profile, market cap and 52-week range
  - valuation: P/E, EPS, P/B and P/S
  - margins, ROE and ROA
  - revenue and EPS growth
  - dividend yield and beta
  - liquidity and debt ratios
  - annual EPS chart
- **Company news** from the last 7 days.
- **Fees.** The default is IBKR Pro Fixed: $0.005 per share, $1 minimum per order, capped at 1% of the trade value. US regulatory fees (SEC, FINRA TAF, CAT) are added on top. You can switch to IBKR Lite or set custom fees. All P/L figures are net of buy and sell fees.
- **Multiple stocks**, with a choice of red-up or green-up colors and light, dark or system themes.
- **JSON export and import** for backups.

Fundamentals and news need a free [Finnhub](https://finnhub.io) API key. It is optional, and the same key covers both.

## Getting started

1. Open the site (the GitHub Pages URL above, or open `index.html` directly).
2. In **Settings**, paste your free [Twelve Data](https://twelvedata.com) API key. For news and fundamentals, also add a free [Finnhub](https://finnhub.io/register) key.
3. Add a position.

API keys and positions are stored only in your browser's localStorage. They are never in the code and never uploaded. To move to another device or browser, use **Export JSON** and **Import backup**.

## Data sources

[Twelve Data](https://twelvedata.com/docs) free plan (8 requests per minute, 800 per day):

- `/price` gives live prices. During market hours they refresh every minute by default.
- `/time_series?interval=1day` gives daily bars. They are used for back-dated buy prices, daily P/L and charts, and are cached once a day.

[Finnhub](https://finnhub.io/docs/api) free plan:

- `/company-news` gives news from the last 7 days, cached for 30 minutes.
- `/stock/profile2` and `/stock/metric?metric=all` give company profiles and fundamentals, cached for 24 hours.

## Notes

- All trades are simulated. Taxes and dividends are not included.
- Fundamentals come from Finnhub's free data. They are for reference only and are not investment advice.
