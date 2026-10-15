# IPO Decision Desk

A free, self-refreshing decision desk for Indian **mainboard and SME IPOs**. It answers one question for each IPO
that is open or about to open: **should a retail investor apply, and what can they realistically expect?**

- **Live dashboard:** https://djsoni99-ux.github.io/ipo-gmp-dashboard/
- **Backtest report:** https://djsoni99-ux.github.io/ipo-gmp-dashboard/backtest.html
- **Plain-English guide:** https://djsoni99-ux.github.io/ipo-gmp-dashboard/guide.html ([PDF](https://djsoni99-ux.github.io/ipo-gmp-dashboard/IPO-Desk-Guide.pdf))

## What makes it different

| Typical GMP site | This desk |
|---|---|
| Shows the grey-market premium (GMP) | Turns GMP, demand, valuation, history and fundamentals into a call: **Apply, Lottery bid, Consider, Skip** |
| Assumes you get shares | Uses **allotment odds** (about 1 in subscription) and shows the gain you would actually get |
| No track record | Every call type is **backtested** over a rolling 13 months, SME and mainboard separately |
| Updated by hand | Refreshed **hourly by GitHub Actions**; no laptop, no server, no AI tokens |

## The one finding to know

Applying to every IPO in the last 13 months would have **lost money** (about -Rs 1.5 lakh across 432 IPOs), even though
the average listing gain was over +11%. Hot IPOs are the hardest to get, so the shares you actually receive come mostly
from weak ones. That effect, **adverse selection**, is why the desk is built around odds rather than headline GMP.
See [[Backtest and Findings|Backtest-and-Findings]].

## Wiki map

- **Project:** [[Roadmap]] · [[Current Status|Current-Status]] · [[Changelog]]
- **Using it:** [[Reading the Dashboard|Reading-the-Dashboard]] · [[FAQ]]
- **How it works:** [[How It Works|How-It-Works]] · [[Decision Method|Decision-Method]] · [[Backtest and Findings|Backtest-and-Findings]] · [[Data Sources|Data-Sources]]
- **Maintaining it:** [[Operations]] · [Security policy](https://github.com/djsoni99-ux/ipo-gmp-dashboard/blob/main/SECURITY.md) · [Claude skill](https://github.com/djsoni99-ux/ipo-gmp-dashboard/tree/main/skills/ipo-decision-desk)

> GMP is an unofficial, off-exchange indicator not recognised by SEBI, NSE or BSE. Nothing here is investment advice.
