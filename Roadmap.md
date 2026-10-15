# Roadmap

Ideas are grouped by horizon and tagged by why they matter. Nothing here is a promise: this is a one-person project and
every item must keep the two ground rules: **no AI tokens in the refresh loop** and **free to run on GitHub**.

Legend: **[Accuracy]** better calls · **[Trust]** more honest evidence · **[Use]** easier to act on · **[Ops]** keeps it running

## Done (October 2026)

- [x] Live GMP from three sources with disagreement flags, hourly refresh, manual Refresh button
- [x] Six-factor listing call with allotment odds and bear / base / bull outcomes
- [x] Research view: 1-5 grade, valuation vs peers, anchor book, broker consensus, long-term view
- [x] Rolling 13-month backtest, SME and mainboard separately, Monte Carlo luck range, costs and tax
- [x] Point-in-time validation of the desk's own calls
- [x] Private-bank design system, mobile layout, dark mode, deep links
- [x] Plain-English guide (web + PDF), Claude skill, security policy, this wiki

## Next (0-3 months)

| Item | Why | Tag |
|---|---|---|
| Keep a daily snapshot of every call the desk makes | Today the track record re-scores past IPOs; a frozen log of live calls is the strongest proof | Trust |
| Post-listing check at 30 / 90 days | The research grade has no proven post-listing edge yet; needs time and a fixed method | Trust |
| Exchange holiday calendar | Blocked-cash days currently skip weekends only | Accuracy |
| Source health page | One place showing when each source last answered and what changed | Ops |
| Alert when a call changes (e.g. Consider to Apply) | Saves checking the page; would use a free channel such as e-mail from Actions | Use |

## Later (3-12 months)

| Item | Why | Tag |
|---|---|---|
| Use actual application counts where exchanges publish them | Odds from 1 / subscription understate chances for small bids | Accuracy |
| Re-fit factor weights yearly on the archive | Weights are judgement-based today; refit only with enough out-of-sample IPOs | Accuracy |
| Grey-market regime indicator | Listing gains swing with market mood; flag hot vs cold phases | Accuracy |
| Family-account planner | Odds improve with more PAN applications; show the trade-off with blocked cash | Use |
| Longer archive (beyond 13 months) as a separate file | More history for rare cases without slowing the page | Trust |

## Not planned

- Automatic bidding or broker integration (decision support only, never execution).
- Paid data feeds or anything that needs a server.
- Personalised advice.

## Open questions

- Should SME calls be stricter by default, given the weaker evidence there?
- Is "Lottery bid" clear to first-time investors, or should it read "Apply only if cash is idle"?

Suggestions are welcome as [GitHub issues](https://github.com/djsoni99-ux/ipo-gmp-dashboard/issues).
