# RATEPULSE — Currency & Crypto Converter

A sleek, matte-black currency and cryptocurrency converter dashboard featuring live exchange rates, a multi-currency comparison table, and interactive 7-day / 30-day trend visualizations.

## Live Demo
[View Live on GitHub Pages](https://motigemeda97-rgb.github.io/ratepulse-converter/)

## Features
- **Live Fiat & Crypto Converter:** Instant conversion across major fiat currencies (USD, EUR, GBP, ETB, JPY, CAD, AUD, CNY, KES, AED, SAR) and cryptocurrencies (BTC, ETH, SOL, BNB, XRP, ADA, DOGE).
- **Quick Controls:** One-click currency swap, quick amount chips, and copy-to-clipboard with toast feedback.
- **Comparison Table & Sparklines:** Searchable and sortable multi-currency table with **All / Fiat / Crypto** filter pills, inline SVG sparklines, and a **7D / 30D** timeframe toggle.
- **Interactive Trend Chart:** Dynamic Chart.js graph showing High, Low, Average, and period change % whenever you click a row in the table.
- **Resilient Live Data:** Pulls real-time rates from `open.er-api.com` and CoinGecko, automatically falling back to built-in reference rates if offline or rate-limited.

## Tech Stack
- **HTML5 & CSS3** — Responsive matte-black UI with emerald, coral, and electric blue accents
- **Vanilla JavaScript** — Live API integration, state management, sorting, and filtering
- **Chart.js & SVG** — Interactive trend charts and inline mini sparklines

## Project Structure
```text
ratepulse-converter/
├── index.html   # Complete self-contained application
└── README.md    # Project documentation