# Changelog

格式：每期一節，最新在上。資料更正會記在對應期別下。
One section per release, newest first. Corrections are logged under the affected release.

## v2026.11 — 創刊基準期 / Baseline release

- 採集標準 / Collection standard: v1.0
- 觀測期間 / Observed: 2026-11-29 – 2026-11-29
- 網站數 / Sites: 50（found 33、not_found 16、unreadable 1）
- 第一期公開資料，作為之後每月比較的基準。
  First public release; later months will be compared against it.
- 採集標準 v1.0 內容：10 隻爬蟲（6 搜尋 + 4 訓練）的 robots.txt 判定、`not_found` 依 RFC 9309 視為全部允許、`unreadable` 一律記為 `unknown`，以及 sitemap、llms.txt、Schema.org 結構化資料與 `sameAs` 的存在與否。為維持歷史快照一致性，本期發布後不事後回補；自下一期起升級至 `v1.1`（新增 `Meta-ExternalAgent`、`Applebot-Extended`、`Bytespider`，共 13 隻）。
  Standard v1.0: robots.txt verdicts for 10 crawlers (6 search + 4 training); `not_found` treated as allow-all per RFC 9309; `unreadable` recorded as `unknown`; presence of sitemap, llms.txt, Schema.org structured data and `sameAs`. Frozen without retroactive backfill; the next release adopts `v1.1` (+3 training crawlers: `Meta-ExternalAgent`, `Applebot-Extended`, `Bytespider`, 13 total).

### 資料更正 / Corrections

（尚無 / None yet）
