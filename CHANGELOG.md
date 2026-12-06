# Changelog

One section per release, newest first. Corrections are logged under the affected release.

## v2026.12 — Nasdaq-100 Expansion & Standard v1.1

- **Collection standard**: `v1.1` (13 crawlers: 6 search + 7 training; added `Meta-ExternalAgent`, `Applebot-Extended`, `Bytespider`)
- **Observed window**: `2026-11-29` – `2026-12-06`
- **Sites**: **150** total (50 Taiwan 50 + 100 Nasdaq-100; `found: 124`, `not_found: 24`, `unreadable: 2`)
- **Highlights**:
  - Added all 100 Nasdaq-100 Index corporate websites (`tags: ["nasdaq100", "us", ...]`).
  - Added bilingual metadata fields (`name_en`, `ticker`, `industry_en`) to `sites.json` and `sites.csv`.
  - Existing Taiwan 50 records retain their original `2026-11-29` observation timestamps (`v1.0` 10-crawler capture, no retroactive backfill; new `v1.1` bots recorded as `unknown` when `found`, `allowed` when `not_found`).

### Corrections

None yet.

---

## v2026.11 — Baseline Release (Taiwan 50)

- **Collection standard**: `v1.0` (10 crawlers: 6 search + 4 training)
- **Observed**: `2026-11-29`
- **Sites**: 50 Taiwan 50 Index constituents (`found: 33`, `not_found: 16`, `unreadable: 1`)
- Frozen baseline snapshot under `snapshots/2026-11/`.

### Corrections

None yet.
