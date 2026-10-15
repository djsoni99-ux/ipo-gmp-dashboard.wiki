# FAQ

**Does my laptop need to be on for the data to refresh?**
No. GitHub runs the refresh on its own servers every hour from 07:30 to 22:30 IST.

**Does it cost anything or use AI tokens?**
No. The repository is public, so GitHub Actions and Pages are free, and no AI model runs in the refresh.

**What is GMP?**
The grey-market premium: the unofficial price at which people trade IPO shares before listing. It is a sentiment signal,
not a guarantee, and is not recognised by SEBI or the exchanges.

**How accurate is GMP?**
Over the last 13 months it moved closely with listing gains (correlation about 0.84) but typically missed by 8-11
percentage points. At 25%+ GMP almost every IPO listed higher; at zero or below, only about 40% did.

**Why does an IPO with a high GMP sometimes say "Lottery bid"?**
Because it is heavily oversubscribed. If your odds are 1 in 50, the expected value of one application is small even
when the listing gain is large.

**Why would applying to every IPO lose money if most list higher?**
You mostly get shares in the IPOs nobody wanted. Hot IPOs are rationed; weak ones are fully allotted. See
[[Backtest and Findings|Backtest-and-Findings]].

**Are SME IPOs different?**
Yes. Bids are larger (2 lots, often over Rs 1 lakh), liquidity is thin and GMP is noisier. The backtest treats them
separately; the best simple SME rule was "only apply when the first GMP quoted is above zero".

**What does the 1-5 research grade mean?**
How the business compares with other recent IPOs in the same segment on growth, profitability, balance sheet and
governance. It helped for mainboard listings but not SME, and has no proven post-listing edge yet.

**Can I see older data?**
Every snapshot is a git commit; open the repository history. The backtest page lets you download the full ledger as CSV.

**Is this investment advice?**
No. It is a personal research tool. Check the offer document and consult a registered adviser before investing.
