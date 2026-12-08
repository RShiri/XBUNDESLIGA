# CLAUDE.md — XBUNDESLIGA

Bundesliga data source for RSoccer (see README.md). RSoccer (`Desktop\RSoccer`) is the only site: front-end changes go
there (`RSoccer/site/`), never here. Its `tools/sync_all.py` runs `bundesliga/weekly_update.py` and imports
`bundesliga_dashboard/` into `RSoccer/bundesliga/`.

- Split out of `RSoccer/pipeline/` on 2026-12-08, same layout as XLALIGA / XEPL / XUCL.
- `league.json` here is a copy of `RSoccer/leagues/bundesliga/league.json` (league.py reads it); change both.
- WhoScored ids are found by range scan (`bundesliga/scrape_range.py`, state `bundesliga/ws_range_<season>.json`), not by
  paging the fixtures calendar (403). `scrape_range.py` kills only its own chromedrivers, never `taskkill /IM`.
- Raw `bundesliga/matches/` is git-ignored. No `.env` in git. No force-push.
- Template for the next leagues (Bundesliga, Ligue 1): RSoccer `tools/new_league.py` copies this repo.
