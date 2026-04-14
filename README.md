# Bitcoin Analysis — Interactive Dashboard

A fully interactive, single-page web app analyzing **8+ years of daily Bitcoin data** (August 2017 – April 2026). Built with vanilla HTML, CSS, and [Plotly.js](https://plotly.com/javascript/) — no backend required, runs entirely in the browser.

## 🌐 Live Demo

**[Open the dashboard →](https://joaquin-stein.github.io/Bitcoin-Analysis/)**

> Enable GitHub Pages: `Settings → Pages → Branch: main → / (root)` then visit the URL above.

---

## 📊 What's Inside

The dashboard has **6 navigable sections**:

| Section | Description |
|---|---|
| **Dashboard** | Key stats at a glance — price history, annual returns, DCA mini-chart |
| **Price** | Full price chart (log scale) with MA 7D / MA 200D, filters by year, daily volume |
| **DCA Simulation** | What $100/day since Aug 2017 would be worth today ($315K invested → $1.47M) |
| **Returns** | Annual performance, monthly seasonality, histogram of 3,156 daily returns |
| **Risk** | Drawdown from ATH, 30D realized volatility, max drawdown per year, market cycles |
| **Insights** | 8 key findings from the data in card format |

---

## 📈 Key Findings

- **+1,484% total return** — $1,000 invested in Aug 2017 → $15,835 by Apr 2026
- **ATH of $124,659** reached in 2024, driven by US spot Bitcoin ETF approvals
- **DCA of $100/day** turned $315,600 into $1,478,892 (+369%)
- **October is the best month** historically (+0.54% avg daily) — the crypto community calls it *"Uptober"*
- **Worst day: −39.5%** on March 12, 2020 (COVID crash)
- **Volatility declining**: 5.4% in 2017 → 2.1% in 2025, signaling market maturation
- **2018 worst year**: −72.3% annual return, −83.2% max drawdown

---

## 🗂️ Data

| Field | Details |
|---|---|
| Source | Binance BTC/USDT daily OHLCV |
| Period | August 17, 2017 → April 7, 2026 |
| Rows | 3,156 daily records |
| Fields | Open, High, Low, Close, Volume, MA 7/30/50/200, Volatility 7D/30D, Drawdown, Cycle Phase, Daily Return %, and more |

The full dataset (`btc_daily_data.csv`) is available in this repository.

---

## 🚀 How to Use

**Option 1 — GitHub Pages (recommended)**
Just open the live demo link above. No installation needed.

**Option 2 — Run locally**
```bash
git clone https://github.com/Joaquin-Stein/Bitcoin-Analysis.git
cd Bitcoin-Analysis
# Open index.html in any modern browser
open index.html
```

**Option 3 — Any static host**
Drop `index.html` onto Netlify, Vercel, or any static hosting provider. All data is embedded in the file — no server needed.

---

## 🛠️ Built With

- **HTML / CSS / JavaScript** — no frameworks
- **[Plotly.js](https://plotly.com/javascript/)** — interactive charts
- **[Inter](https://fonts.google.com/specimen/Inter)** — typography
- All chart data is embedded directly in the HTML file

---

## 📄 License

MIT — free to use, share, and modify.
