# Current status

_Last reviewed: 16 October 2026. Live numbers move every day; the dashboard and backtest page are always current._

## Health

| Part | State | Detail |
|---|---|---|
| Live dashboard | Live | GitHub Pages, public |
| Hourly refresh (`refresh.yml`) | Running | 07:30-22:30 IST every hour, plus 02:00 IST |
| Daily archive (`archive.yml`) | Running | 21:30 IST; runs both test suites first |
| Tests | Passing | `test_backtest.js` (15), `test_decide.js` (11) |
| Data sources | All answering | InvestorGain, Chittorgarh, IPO Watch |
| Cost | Rs 0 | Public repo: Actions and Pages are free; no AI tokens |

## Coverage

- **Archive:** 432 listed IPOs from September 2025 to October 2026 (279 SME, 153 mainboard), rolling 13 months.
- **Deep fundamentals:** about 94 recent IPOs with financials, KPIs, peers, anchor book and broker reviews.
- **Live slate:** every IPO upcoming, open or recently closed on InvestorGain.

## Evidence so far

| Question | Answer | Confidence |
|---|---|---|
| Do Apply calls beat Skip calls? | Yes: listed higher 93% vs 40% (81 IPOs, point-in-time) | Good, one market phase |
| Is GMP useful? | Yes: correlation about 0.84, typical miss 8-11 points | Good |
| Does applying to everything pay? | No: about -Rs 1.5 lakh over 13 months | Good |
| Does the research grade predict listing? | Mainboard yes (92% vs 60%), SME no | Moderate, small groups |
| Does it predict performance after listing? | Not yet | Too early |

## Known limitations

- Older InvestorGain pages are paywalled to the last 3 GMP readings, so some history lacks closing-day GMP (flagged `limited`).
- Allotment odds use subscription, not application counts; small bids may do slightly better.
- Blocked-cash timing ignores exchange holidays.
- GitHub's scheduler can start runs 5-20 minutes late or skip one at busy times.
- Unofficial sources can change their pages without notice; see [[Data Sources|Data-Sources]] for the repair routine.

See [[Roadmap]] for what is planned next.
