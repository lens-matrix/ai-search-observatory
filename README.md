# AI Search Observatory

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24895393.svg)](https://doi.org/10.5281/zenodo.24895393)

**English** | [繁體中文](./README.zh-TW.md)

An open observatory tracking how benchmark corporate websites configure AI search and AI training crawlers (`robots.txt`), XML sitemaps, `llms.txt`, and homepage structured data (`Schema.org`).

It contains only independently verifiable public technical facts — **no scores, no rankings, and zero private user evaluations from Lens Matrix**. Researchers, journalists, and practitioners are welcome to reuse this dataset directly to save crawling and data-cleaning effort.

- **Latest release**: `v2026.12.1` (Observed: 2026-11-29 – 2026-12-06, 150 corporate websites — Taiwan 50 & Nasdaq-100 Index constituents (corporate websites))
- **Collection standard**: `v1.1` (13 crawlers)
- **Interactive web view & free check**: https://www.lens-matrix.com/data
- **DOI (all versions)**: [10.5281/zenodo.24895393](https://doi.org/10.5281/zenodo.24895393)
- **License**: [CC BY 4.0](LICENSE)

---

## This Release at a Glance (`v2026.12.1`)

| Metric | Sites |
| --- | ---: |
| `robots.txt` present (`found`) | 124 |
| `robots.txt` absent (`not_found`, open default) | 24 |
| `robots.txt` unreadable (`unreadable`) | 2 |
| Blocks ≥1 AI search crawler | 4 |
| Blocks ≥1 AI training crawler | 11 |
| Has readable XML sitemap (`found`) | 103 |
| XML sitemap unreadable (`unreadable`, blocked probe) | 18 |
| Has `/llms.txt` | 28 |
| Has homepage structured data (`Schema.org`) | 72 |
| Declares `sameAs` entity links | 51 |

---

## Update Cadence & Coverage Policy

This observatory follows a dual-track update model:

1. **Quarterly re-observation of existing cohorts**: Websites already included in the observatory are re-checked on a regular quarterly cadence to build a reliable longitudinal time series. Cross-release change summaries compare only the shared set of websites present in both releases.
2. **Ad-hoc additions by topic or research need**: New companies and global benchmark cohorts (e.g., index constituents or thematic studies) may be added between quarterly cycles as needed for research or articles. Every record carries its own `observed_at` timestamp and lowercase `tags`, so analysts can filter cleanly by cohort without mixing observation windows.

---

## Files

```text
snapshots/
  2026-12.1/          Frozen release (never modified retroactively)
    sites.csv
    sites.json
    metadata.json
  latest/           Always mirrors the most recent release
```

- `sites.json`: One JSON object per website with nested `crawlers`.
- `sites.csv`: Flattened UTF-8 (no BOM, CRLF) table; array fields are `;`-delimited, and each crawler has its own `bot_*` column (e.g., `bot_gptbot`). In Excel, use **Data → From Text/CSV** with UTF-8 encoding.
- `metadata.json`: Release version, observation window, record count, and aggregate summary.

---

## Field Definitions

| Field | Type | Description |
| --- | --- | --- |
| `domain` | string | Primary key. Lowercased, stripped of `www.`, port, and path. |
| `name` | string | Company name (Traditional Chinese or primary name). |
| `name_en` | string | Official English company name. |
| `ticker` | string | Stock ticker symbol (e.g., `2330.TW`, `NVDA`). |
| `industry` | string | Industry classification (Traditional Chinese). |
| `industry_en` | string | Industry classification (English). |
| `tags` | string[] | Lowercase cohort, region, and industry tags (e.g., `tw50`, `nasdaq100`, `taiwan`, `us`, `semiconductor`). |
| `observed_at` | string | Observation timestamp (ISO 8601, UTC). |
| `robots_status` | enum | `found` / `not_found` / `unreadable` (see below). |
| `fetch_method` | enum | How `robots.txt` was obtained: `direct`, `rendered_proxy`, or `none`. |
| `crawlers` | object | Per-crawler `robots.txt` verdict: `allowed` / `blocked` / `unknown`. |
| `search_bots_blocked` | string[] | Search / live-retrieval crawlers blocked by `robots.txt`. |
| `training_bots_blocked` | string[] | Model-training crawlers blocked by `robots.txt`. |
| `has_sitemap` | boolean | Whether a readable XML sitemap was found. |
| `sitemap_status` | enum | `found` / `not_found` / `unreadable` (`unreadable` means probe was blocked, not that sitemap is missing). |
| `has_llms_txt` | boolean | Whether `/llms.txt` exists at the root (recorded neutrally; not a quality signal). |
| `has_structured_data` | boolean | Whether homepage raw HTML contains Schema.org JSON-LD or Microdata. |
| `schema_types` | string[] | Schema.org types declared on the homepage. |
| `has_same_as` | boolean | Whether structured data includes `sameAs` entity links. |

**Crawlers observed in `v1.1` (13 total)**:
- Search & live retrieval (6): `Googlebot`, `Bingbot`, `OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Claude-SearchBot`
- Model training (7): `GPTBot`, `ClaudeBot`, `Google-Extended`, `CCBot`, `Meta-ExternalAgent`, `Applebot-Extended`, `Bytespider`

---

## Reading `robots_status`

- **`found`**: `robots.txt` was retrieved and parsed per RFC 9309; each crawler is marked `allowed` or `blocked`.
- **`not_found`**: The site does not serve a `robots.txt` file. Under RFC 9309, this means all crawlers are permitted by default (`allowed`). This is a normal open configuration, not an error.
- **`unreadable`**: No parsable plain-text `robots.txt` could be obtained at observation time. All crawlers are recorded as `unknown` and blocked arrays are empty. **This does not imply the site is broken or blocking AI** — only that the file could not be read automatically.

---

## Method, Versioning & Limitations

- Each site's homepage and `/robots.txt` are read once per observation cycle using a consistent procedure. Verdicts reflect `robots.txt` directives only and do not infer server-side access-control behavior.
- **No retroactive backfill**: Historical releases (such as `v2026.11`, standard `v1.0` with 10 crawlers) are frozen as captured. Records captured under `v1.0` show `unknown` for the three `v1.1` training crawlers when `robots_status` is `found`, and `allowed` when `not_found`. Cross-release diffs compare only the shared crawler set.
- Corporate websites are selected at the parent/corporate level rather than consumer storefronts or subsidiary product portals.

---

## Disclaimer

Provided "as is" for research and reference. It is not investment, legal, or security advice, nor an evaluation of any company. Errors are possible; please verify independently before relying on it.

---

## Corrections & Free Re-check

If your company is listed and you believe a record is inaccurate, or you have updated your website configuration and would like a fresh observation, please contact us. We re-check **within 7 business days at no cost**, update `latest/`, and log the correction in [CHANGELOG.md](CHANGELOG.md).

- **Email**: george@lens-matrix.com
- **GitHub Issue**: [Submit a data correction / re-check request](https://github.com/lens-matrix/ai-search-observatory/issues/new/choose)

---

## License & Citation

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Free to share, adapt, and use commercially with attribution:

> Lens Matrix (2026). *AI Search Observatory*, v2026.12.1. https://doi.org/10.5281/zenodo.24895393 | https://github.com/lens-matrix/ai-search-observatory

Machine-readable citation metadata: [CITATION.cff](CITATION.cff).
