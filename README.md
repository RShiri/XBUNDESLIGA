# XBUNDESLIGA — Bundesliga data source for RSoccer

Scrapes and builds Bundesliga (2026/27) for **RSoccer** (https://rshiri.github.io/RSoccer/, repo RShiri/RSoccer),
the one site for every competition. This repo has no site of its own: RSoccer imports `bundesliga_dashboard/`.

Same shape as XLALIGA / XEPL / XUCL:

| Folder / file | What it is |
|---|---|
| `bundesliga/` | the pipeline: FotMob fixtures (`build_schedule.py`), WhoScored scrape (`scrape_range.py`), xG, journal |
| `bundesliga/schedules/` | `SCHEDULE_<season>.json`, fixtures + results (tracked) |
| `bundesliga/matches/<season>/` | raw scrapes, ~2 MB each (git-ignored, local only) |
| `bundesliga_dashboard/` | builders + their output (data, matches_detail, player_lab, team_pages, ...) |
| `bundesliga_update.py` | fixtures → scrape new ids → every builder |
| `bundesliga/weekly_update.py` | `bundesliga_update.py`, then commit + push this repo |
| `league.json` | the competition's config (names, colours, FotMob id 55, WhoScored URL) |
| `xg_core/` ... | the shared calibrated xG / xA / xGOT models |

Nothing here is scheduled on its own: RSoccer's single task (`\RSoccer\RSoccer_Update`,
`tools/sync_all.py --auto`) runs `bundesliga/weekly_update.py` when a Bundesliga match is due, then imports and publishes.

```
py bundesliga_update.py --no-scrape     # rebuild from what is on disk
py bundesliga/weekly_update.py          # full update + push
```
