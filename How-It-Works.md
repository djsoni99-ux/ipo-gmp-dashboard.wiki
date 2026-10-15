# How it works

```
          Public data sites                    GitHub (free, public repo)                       You
  ┌──────────────────────────┐      ┌─────────────────────────────────────────┐      ┌──────────────────┐
  │ InvestorGain  (GMP, sub) │      │ Actions, hourly:                        │      │ Browser          │
  │ Chittorgarh   (dates,    │ ───► │   fetch_ipo.py  -> ipo.json, history    │      │  index.html      │
  │   financials, anchors)   │      │   insights.py   -> insights.json        │ ───► │  backtest.html   │
  │ IPO Watch     (2nd GMP)  │      │ Actions, daily:                         │ Pages│  guide.html      │
  └──────────────────────────┘      │   tests, build_archive.py -> archive    │      │  decide.js runs  │
                                    │ commits data only when it changed       │      │  here, live GMP  │
                                    └─────────────────────────────────────────┘      │  overlay every   │
                                                                                     │  3 minutes       │
                                                                                     └──────────────────┘
```

## Three layers

1. **Collect (Python, standard library only).** Small scripts read the same public JSON and HTML the sites use, join
   them by company name, and write plain JSON files. No database, no API keys.
2. **Decide (JavaScript in your browser).** `decide.js` scores each IPO and `backtest.js` replays history. The same
   engine powers the dashboard, the backtest page, the tests and the Claude skill, so there is one version of the logic.
3. **Show (static pages).** GitHub Pages serves the HTML. While a tab is open the page re-reads InvestorGain every
   3 minutes and the published snapshot every 5 minutes; the Refresh button does it on demand.

## Why this design

- **No laptop needed:** everything runs on GitHub's servers on a schedule.
- **No AI tokens:** the original version had Claude rewrite the page every hour and burned through usage limits.
  Now Claude is only used to change the code, never to run it.
- **Free:** public repositories get unlimited Actions minutes and free Pages.
- **Auditable:** every data change is a git commit, so any past snapshot can be inspected.

## Files at a glance

| File | Role |
|---|---|
| `fetch_ipo.py` | Live GMP, prices, dates, subscription from three sources |
| `insights.py` | Financials, KPIs, peers, category subscription, anchor book, broker reviews |
| `build_archive.py` | 13-month history of listed IPOs for the backtest |
| `decide.js` | Listing call, odds, scenarios, research grade |
| `backtest.js` | Ledger, costs, tax, capital blocked, Monte Carlo, calibration |
| `index.html` / `backtest.html` / `guide.html` | The three pages; `ui.css` is the shared design system |
| `.github/workflows/` | `refresh.yml` (hourly) and `archive.yml` (daily) |
| `skills/ipo-decision-desk/` | Claude skill and terminal report |

Details: [[Decision Method|Decision-Method]] · [[Data Sources|Data-Sources]] · [[Operations]]
