# AI Search Observatory

每季定期更新，收錄各主題與國內外指標企業官網（首期起點包含台灣 50 成分股等公開名單，後續持續擴充）對 AI 搜尋與 AI 訓練爬蟲的開放狀態，以及幾項機器可讀的網站基礎設定。只收錄任何人都能自行驗證的事實，不含評分或排名，亦絕不包含任何用戶在 Lens Matrix 檢測工具上的私人檢測紀錄。如果你也在研究 AI 搜尋或 GEO，歡迎直接引用這份整理好的資料，省下自行開發爬蟲與清洗口徑的成本。

A quarterly open observatory tracking how benchmark corporate websites (starting with Taiwan 50 constituents and expanding across global topics) treat AI search and AI training crawlers, plus machine-readable site basics. It contains only facts anyone can verify independently — no scores, no rankings, and zero private user evaluations from Lens Matrix. Researchers and practitioners are welcome to reuse this dataset directly to save crawling and data-cleaning effort.

- 最新一期 / Latest release: **v2026.11**（觀測期間 2026-11-29 – 2026-11-29，50 個網站）
- 採集標準 / Collection standard: **v1.0**
- 完整報告與免費檢測 / Full report and free check: https://www.lens-matrix.com/data

## 本期概況 / This release at a glance

| 項目 / Item | 網站數 / Sites |
| --- | --- |
| robots.txt 存在 / `found` | 33 |
| robots.txt 不存在 / `not_found` | 16 |
| robots.txt 無法判讀 / `unreadable` | 1 |
| 擋下至少一隻搜尋爬蟲 / Blocks ≥1 search crawler | 3 |
| 擋下至少一隻訓練爬蟲 / Blocks ≥1 training crawler | 3 |
| 有 sitemap / Has sitemap | 22 |
| 有結構化資料 / Has structured data | 11 |

## 檔案 / Files

```
snapshots/
  2026-11/        本期固定版本，發布後不再修改 / frozen once published
    sites.csv
    sites.json
    metadata.json
  latest/         永遠指向最新一期 / always the most recent release
```

- `sites.json`：每個網站一筆物件，`crawlers` 為巢狀物件。One object per site; `crawlers` is nested.
- `sites.csv`：同一份資料攤平成一列一站，UTF-8（無 BOM）、CRLF 換行；陣列欄位以 `;` 分隔，每隻爬蟲獨立一欄（如 `bot_gptbot`）。Excel 使用者請用「資料 → 從文字/CSV」並選 UTF-8 匯入。Same data flattened, UTF-8 without BOM; array fields joined with `;`, one column per crawler.
- `metadata.json`：期別、觀測期間、筆數與彙總數字。Release info, observation window, counts.

## 欄位定義 / Field definitions

| 欄位 / Field | 型別 / Type | 說明 | Description |
| --- | --- | --- | --- |
| `domain` | string | 主鍵。小寫、去掉 `www.`、埠號與路徑 | Primary key. Lowercased, without `www.`, port or path |
| `name` | string | 公司名稱 | Company name (Traditional Chinese) |
| `industry` | string | 產業分類（中文） | Industry group (Traditional Chinese) |
| `tags` | string[] | 小寫英文標籤，含產業 | Lowercase tags, including industry |
| `observed_at` | string | 觀測時間（ISO 8601, UTC） | Observation time (ISO 8601, UTC) |
| `robots_status` | enum | `found` / `not_found` / `unreadable`，見下方說明 | See notes below |
| `fetch_method` | enum | 取得 robots.txt 內容的方式：`direct` 直接取得；`rendered_proxy` 直接連線被拒，改經瀏覽器渲染代理取得；`none` 沒有取得可解析的內容 | How robots.txt content was obtained: `direct`; `rendered_proxy` (direct request refused, fetched via a rendering proxy); `none` (no parsable content) |
| `crawlers` | object | 10 隻爬蟲各自的 robots.txt 判定：`allowed` / `blocked` / `unknown` | Per-crawler robots.txt verdict |
| `search_bots_blocked` | string[] | 被擋的搜尋／即時查詢爬蟲 | Search / live-retrieval crawlers that are blocked |
| `training_bots_blocked` | string[] | 被擋的模型訓練爬蟲 | Model-training crawlers that are blocked |
| `has_sitemap` | boolean | 找得到 XML sitemap | An XML sitemap was found |
| `has_llms_txt` | boolean | 網站根目錄有 `/llms.txt`（僅記錄存在與否，主要 AI 服務目前未讀取此檔，不代表較佳） | `/llms.txt` exists (recorded only; major AI services do not currently read it, so this is not a quality signal) |
| `has_structured_data` | boolean | 首頁有 Schema.org 結構化資料 | Homepage carries Schema.org structured data |
| `schema_types` | string[] | 首頁出現的 Schema.org 類型 | Schema.org types found on the homepage |
| `has_same_as` | boolean | 結構化資料含 `sameAs`（連到官方社群或百科頁） | Structured data includes `sameAs` links |

觀測的爬蟲 / Crawlers observed: `Googlebot`, `Bingbot`, `OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Claude-SearchBot`, `GPTBot`, `ClaudeBot`, `Google-Extended`, `CCBot`。前 6 隻屬搜尋與即時查詢，後 4 隻屬模型訓練。The first six serve search and live retrieval; the last four collect training data.

## 三種 robots 狀態怎麼讀 / Reading `robots_status`

- **`found`**：讀到 robots.txt，逐隻依規則判定 `allowed` 或 `blocked`。
  robots.txt was read; each crawler is judged against its rules.
- **`not_found`**：網站沒有 robots.txt。依 RFC 9309，這代表所有爬蟲都可以抓取，所以 10 隻一律記為 `allowed`。這是正常的預設開放狀態，不是缺失，也不是錯誤。
  The site has no robots.txt. Under RFC 9309 that means every crawler may fetch, so all ten are recorded as `allowed`. This is the normal open default, not a defect.
- **`unreadable`**：robots.txt 的網址有回應，但在觀測當下沒能取得可解析的內容（例如回應被中途擋下或格式無法辨識）。10 隻一律記為 `unknown`，兩個 blocked 陣列為空。**這不代表網站故障，也不代表網站封鎖了 AI**，只代表我們這次沒有讀到。
  The robots.txt URL responded, but no parsable content could be obtained at observation time. All ten crawlers are `unknown` and both blocked lists are empty. **This does not mean the site is broken or that it blocks AI** — only that we could not read the file this time.

## 方法與限制 / Method and limitations

- 每個網站在觀測期間內以固定流程讀取一次首頁與 `/robots.txt`。判定只看 robots.txt 文字規則，不代表網站實際是否對爬蟲放行。
  Each site's homepage and `/robots.txt` are read once per release with a fixed procedure. Verdicts reflect robots.txt rules only, not whether the site actually serves the crawler.
- 網站隨時可能更新，本資料只代表 `observed_at` 當下的狀態。
  Websites change; each record reflects the state at `observed_at` only.
- **版本演進不回補原則**：本期 `v2026.11` 採 `v1.0` 標準（觀測 10 隻爬蟲），為維持歷史時間點一致性，發布後不事後回補欄位。自下一期起升級至 `v1.1` 標準（新增 `Meta-ExternalAgent`、`Applebot-Extended`、`Bytespider`，共 13 隻），跨期比較僅針對兩期共同觀測之爬蟲計算。
  **No retroactive backfill**: `v2026.11` uses collection standard `v1.0` (10 crawlers) and is frozen as captured. Starting with the next release (`v1.1`), three additional training crawlers (`Meta-ExternalAgent`, `Applebot-Extended`, `Bytespider`, 13 total) will be tracked; cross-release diffs compare only the shared crawler set.
- 網址選擇企業本身的官網（金控用金控網站、電信用企業網站），不含銀行、門號或產品網站。
  We use each company's own corporate site, not bank, product or service sites.

## 免責聲明 / Disclaimer

本資料依「現況」提供，僅供研究與參考，不構成投資、法律或資安建議，也不是對任何企業的評價。資料可能有誤，使用前請自行驗證。

Provided "as is" for research and reference. It is not investment, legal or security advice, and it is not an assessment of any company. Errors are possible; verify before relying on it.

## 資料更正與免費複測 / Corrections and free re-check

如果您是名單中的企業，認為資料有誤，或已調整網站設定希望重新觀測，歡迎聯絡我們。我們會在 **7 個工作天內** 免費複測，確認後更正並記錄在 [CHANGELOG.md](CHANGELOG.md)。

If your company is listed and you believe a record is wrong, or you have changed your site and want it observed again, contact us. We re-check **within 7 business days at no cost**, correct confirmed errors and log them in [CHANGELOG.md](CHANGELOG.md).

- Email：george@lens-matrix.com
- GitHub Issue：使用「資料更正／免費複測」範本 / use the "Data correction / re-check" template — https://github.com/lens-matrix/ai-search-observatory/issues/new/choose

## 授權與引用 / License and citation

資料以 [CC BY 4.0](LICENSE) 授權，可自由轉載、改作與商用，請註明出處：

Licensed under [CC BY 4.0](LICENSE). Free to share and adapt, including commercially, with attribution:

> Lens Matrix, *AI Search Observatory — Taiwan 50*, v2026.11. https://github.com/lens-matrix/ai-search-observatory

機器可讀的引用資訊見 [CITATION.cff](CITATION.cff)。Machine-readable citation: [CITATION.cff](CITATION.cff).
