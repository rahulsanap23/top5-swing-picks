# Top 5 Swing Picks: news collector

Feeds the weekday 8:30 AM IST **Top 5 Swing Picks** Claude task, which reads
`output/latest.json` before it picks the day's 5 swing trades. Nothing else uses
this repo, and this repo uses nothing else.

GitHub Actions (`.github/workflows/collect.yml`) runs `collector.py` at 6:31 AM,
7:37 AM and 8:13 PM IST, and commits `output/latest.json` plus dated copies in
`output/history/` (kept 10 days).

`latest.json` holds:

- `headlines`: broker buy calls, technical picks, upgrades, new coverage, target
  changes, and promoter/insider buying or selling, from Google News search feeds and
  a few outlets' RSS feeds. Each has title, outlet, link, IST publish time and tags
  (`picks`, `technical`, `research`, `upgrade`, `negative`, `insider_buy`,
  `insider_sell`, `deal`). Headlines are pointers; the morning task opens the
  articles for the actual levels.
- `deals`: NSE bulk and block deals for the latest trading day, largest first.
- `sast`: NSE SAST Reg 29 filings (promoter and 5%+ holder acquisitions/sales).
  nseindia.com sometimes blocks data-centre IPs; `status.feeds.nse_sast` says so.
- `status`: which feeds worked on this run.

Standard library only; no secrets. Offline test with saved responses:
`python3 collector.py --out /tmp/out --from <fixtures folder>`.
Run it by hand from the Actions tab ("collect" → "Run workflow").

The repo must stay **public**: the morning task downloads
`https://raw.githubusercontent.com/rahulsanap23/top5-swing-picks/main/output/latest.json`
without a login.
