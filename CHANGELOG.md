# Changelog

One section per release, newest first. Corrections are logged under the affected release.

## v2026.12.1 — Three-State `sitemap_status` Fairness Update

- **Collection standard**: `v1.1` (13 crawlers: 6 search + 7 training)
- **Observed window**: `2026-11-29` – `2026-12-06`
- **Sites**: **150** total (50 Taiwan 50 + 100 Nasdaq-100)
- **What changed**:
  - Added `sitemap_status` (`found` / `not_found` / `unreadable`) to `sites.json`, `sites.csv`, and `metadata.json` (`found: 103`, `not_found: 29`, `unreadable: 18`), matching our three-state fairness policy for `robots_status`.
  - Sites whose XML sitemap probe was blocked by access controls (6 in Taiwan 50, 12 in Nasdaq-100) are now explicitly labeled `unreadable` instead of being conflated with `not_found`.
  - Retained `has_sitemap` (boolean) for backward compatibility.

### Corrections

None yet.

---

## v2026.12 — Nasdaq-100 Expansion & Standard v1.1

- **Collection standard**: `v1.1` (13 crawlers: 6 search + 7 training; added `Meta-ExternalAgent`, `Applebot-Extended`, `Bytespider`)
- **Observed window**: `2026-11-29` – `2026-12-06`
- **Sites**: **150** total (50 Taiwan 50 + 100 Nasdaq-100; `found: 124`, `not_found: 24`, `unreadable: 2`)
- Added all 100 Nasdaq-100 Index corporate websites (`tags: ["nasdaq100", "us", ...]`) and bilingual metadata fields (`name_en`, `ticker`, `industry_en`).

---

## v2026.11 — Baseline Release (Taiwan 50)

- **Collection standard**: `v1.0` (10 crawlers: 6 search + 4 training)
- **Observed**: `2026-11-29`
- **Sites**: 50 Taiwan 50 Index constituents (`found: 33`, `not_found: 16`, `unreadable: 1`)
- Frozen baseline snapshot under `snapshots/2026-11/`.
