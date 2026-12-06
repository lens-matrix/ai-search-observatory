# AI 搜尋公開數據觀測站（AI Search Observatory）

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24895393.svg)](https://doi.org/10.5281/zenodo.24895393)

[English](./README.md) | **繁體中文**

長期追蹤各主題與國內外指標企業官網的公開技術設定：包含 `robots.txt` 對 AI 搜尋與 AI 模型訓練爬蟲的開放狀態、XML 網站地圖（Sitemap）、`llms.txt`，以及首頁結構化資料（`Schema.org`）。

本資料庫只收錄任何人都能從公開網頁自行驗證的客觀事實——**不含評分、不含排名，亦絕不包含任何用戶在 Lens Matrix 檢測工具上的私人檢測紀錄**。如果你也在研究 AI 搜尋、GEO 或企業網站技術架構，歡迎直接引用這份整理好的資料，省下自行開發爬蟲與清洗口徑的成本。

- **最新版本**：`v2026.12.1`（觀測期間：2026-11-29 – 2026-12-06，共 150 家企業官網）
- **採集標準**：`v1.1`（13 隻爬蟲）
- **互動總覽與免費檢測**：https://www.lens-matrix.com/data
- **永久學術編號（DOI）**：[10.5281/zenodo.24895393](https://doi.org/10.5281/zenodo.24895393)
- **授權條款**：[CC BY 4.0](LICENSE)

---

## 本期概況（`v2026.12.1`）

| 項目 | 網站數 |
| --- | ---: |
| `robots.txt` 存在（`found`） | 124 |
| `robots.txt` 未設置（`not_found`，依標準預設開放） | 24 |
| `robots.txt` 無法讀取（`unreadable`） | 2 |
| 封鎖至少一隻搜尋／即時檢索類爬蟲 | 4 |
| 封鎖至少一隻模型訓練類爬蟲 | 11 |
| 有可讀取的 XML 網站地圖（`found`） | 103 |
| 網站地圖無法讀取（`unreadable`，讀取被擋，不代表未設置） | 18 |
| 有 `/llms.txt` | 28 |
| 首頁有結構化資料（`Schema.org`） | 72 |
| 宣告 `sameAs` 官方身分連結 | 51 |

---

## 更新節奏與收錄原則

本觀測站採用雙軌更新機制：

1. **已收錄名單每季固定重測**：已經納入觀測站的公司名單，會按季定期重新量測並發布正式快照，累積可追蹤的時間序列；跨期變化統計僅比對兩期共同存在的網站。
2. **依研究與發文需求不定期新增公司**：平常會視專題研究、文章或測試需求，隨時新增國內外企業或主題組合（如指數成分股）至總清單。每一筆資料皆自帶獨立的 `observed_at` 採樣時間與小寫 `tags` 標籤，分析時可依標籤篩選對應樣本群，不會混淆觀測時間。

---

## 檔案結構

```text
snapshots/
  2026-12.1/          本期固定歷史快照（發布後不事後修改）
    sites.csv
    sites.json
    metadata.json
  latest/           永遠指向最新一期副本
```

- `sites.json`：每個網站一筆物件，`crawlers` 為巢狀物件。
- `sites.csv`：同一份資料攤平成一列一站，UTF-8（無 BOM、CRLF 換行）；陣列欄位以 `;` 分隔，每隻爬蟲獨立一欄（如 `bot_gptbot`）。Excel 使用者建議透過「資料 → 從文字/CSV」並選 UTF-8 匯入。
- `metadata.json`：期別、觀測期間、筆數與彙總統計。

---

## 欄位定義

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `domain` | string | 主鍵。統一小寫，去除 `www.`、埠號與路徑。 |
| `name` | string | 公司名稱。 |
| `name_en` | string | 英文公司名稱。 |
| `ticker` | string | 股票代碼（如 `2330.TW`、`NVDA`）。 |
| `industry` | string | 產業分類（中文）。 |
| `industry_en` | string | 產業分類（英文）。 |
| `tags` | string[] | 小寫分類標籤（含組合、地區、產業，如 `tw50`、`nasdaq100`、`taiwan`、`us`、`semiconductor`）。 |
| `observed_at` | string | 觀測時間（ISO 8601，UTC）。 |
| `robots_status` | enum | `found` / `not_found` / `unreadable`（詳見下方說明）。 |
| `fetch_method` | enum | 取得 `robots.txt` 的方式：`direct`（直接讀取）、`rendered_proxy`（經渲染代理讀取）或 `none`（未取得可解析內容）。 |
| `crawlers` | object | 各爬蟲的 `robots.txt` 規則判定：`allowed` / `blocked` / `unknown`。 |
| `search_bots_blocked` | string[] | 被 `robots.txt` 封鎖的搜尋／即時檢索類爬蟲。 |
| `training_bots_blocked` | string[] | 被 `robots.txt` 封鎖的模型訓練類爬蟲。 |
| `has_sitemap` | boolean | 是否找到可讀取的 XML 網站地圖。 |
| `sitemap_status` | enum | 網站地圖狀態：`found`（已取得）／`not_found`（未設置）／`unreadable`（讀取被擋，不代表未設置）。 |
| `has_llms_txt` | boolean | 網站根目錄是否有 `/llms.txt`（僅中性記錄存在與否，不代表優劣）。 |
| `has_structured_data` | boolean | 首頁原始 HTML 是否含 `Schema.org`（JSON-LD 或 Microdata）。 |
| `schema_types` | string[] | 首頁宣告的 `Schema.org` 類型清單。 |
| `has_same_as` | boolean | 結構化資料是否包含 `sameAs` 官方身分連結。 |

**`v1.1` 觀測的 13 隻爬蟲**：
- 搜尋與即時檢索類（6 隻）：`Googlebot`、`Bingbot`、`OAI-SearchBot`、`ChatGPT-User`、`PerplexityBot`、`Claude-SearchBot`
- 模型訓練類（7 隻）：`GPTBot`、`ClaudeBot`、`Google-Extended`、`CCBot`、`Meta-ExternalAgent`、`Applebot-Extended`、`Bytespider`

---

## 三種 `robots_status` 狀態說明

- **`found`**：成功取得 `robots.txt` 並依 RFC 9309 解析，逐隻標記為 `allowed` 或 `blocked`。
- **`not_found`**：網站未設置 `robots.txt`。依國際標準 RFC 9309，這代表預設允許所有爬蟲讀取，因此全數記為 `allowed`。此屬常見正常配置，並非缺漏或錯誤。
- **`unreadable`**：觀測當下未能透過自動化程序取得可解析的純文字檔。各爬蟲一律記為 `unknown`，封鎖清單留空。**這不代表網站故障，也不代表網站封鎖 AI**，僅代表當次無法自動讀取。

---

## 觀測方法、版本演進與限制

- 每個網站在觀測週期內以固定流程讀取一次首頁與 `/robots.txt`。判定僅依據 `robots.txt` 文字規則，不推論防火牆或伺服器端行為。
- **版本演進不回補原則**：歷史快照（如創刊號 `v2026.11`，採 `v1.0` 10 隻爬蟲）發布後不事後回補；舊批次收錄的網站於 `v1.1` 新增之 3 隻訓練爬蟲欄位，若 `robots_status` 為 `found` 則標為 `unknown`，若為 `not_found` 則依 RFC 9309 標為 `allowed`。跨期比較僅針對兩期共同觀測之爬蟲計算。
- 網址一律選取企業本身官網（如金控官網、企業主網域），不選取純消費購物賣場或單一產品子站。

---

## 免責聲明

本資料依「現況」提供，僅供研究與參考，不構成投資、法律或資安建議，亦非對任何企業之評價。資料可能有誤，使用前請自行查證。

---

## 企業資料更正與免費複測

如果您是名單上的企業，認為資料有誤或已更新官網設定希望重新觀測，歡迎隨時聯絡我們。我們將於 **7 個工作天內** 免費重新量測，更新至 `latest/` 並記錄於 [CHANGELOG.md](CHANGELOG.md)。

- **Email**：george@lens-matrix.com
- **GitHub Issue**：[提交資料更正／免費複測表單](https://github.com/lens-matrix/ai-search-observatory/issues/new/choose)

---

## 授權與引用

資料以 [創用 CC 姓名標示 4.0（CC BY 4.0）](LICENSE) 授權，可自由轉載、改作與商業利用，引用時請註明出處：

> Lens Matrix (2026). *AI Search Observatory*, v2026.12.1. https://doi.org/10.5281/zenodo.24895393 | https://github.com/lens-matrix/ai-search-observatory

機器可讀引用格式見 [CITATION.cff](CITATION.cff)。
