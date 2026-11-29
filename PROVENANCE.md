# Provenance: Louisiana 2025 First Extraordinary Session

This repo is the archive of one finished legislative session: **Louisiana 2025 First Extraordinary Session**
(OpenStates session id `2025s1`, 2025-10-23 to 2025-10-24). It holds only that session's folder:

    country:us/state:la/sessions/2025s1/

| | |
|---|---|
| Bills | 12 |
| Files | 30 |
| Bills with roll-call votes | 6 |
| OpenStates' count when copied | 12 (API 2026-11-28) |
| Source | the raw history: [`govbot-history/la-legislation-scraper`](https://github.com/govbot-history/la-legislation-scraper) |
| Source commit | [`d13f1a5ef30c6fffecf7dd57f65ff08bf45b1cdf`](https://github.com/govbot-history/la-legislation-scraper/tree/d13f1a5ef30c6fffecf7dd57f65ff08bf45b1cdf) (2026-01-12T08:19:00+00:00) |
| Built on | 2026-11-29 |

**How it was built**

- The source commit above is the last scrape that held this session. Its `_data/la/` was formatted
  by Govbot's formatter (`actions/format/main.py`, govbot main at [`c254de996cd164a123d0a7739968c4c5d13cc50a`](https://github.com/chihacknight/govbot/tree/c254de996cd164a123d0a7739968c4c5d13cc50a)) into an empty repo.
- `backfill_logs.py` then replayed every scrape in the source repo (252 scrapes), so
  **`first_seen` = the date of the first scrape that had the item**.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
