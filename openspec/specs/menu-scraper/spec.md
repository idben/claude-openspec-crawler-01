# menu-scraper Specification

## Purpose
TBD - created by archiving change add-sushiro-menu-scraper. Update Purpose after archive.
## Requirements
### Requirement: 菜單資料抓取
系統 SHALL 從壽司郎台灣官網 (https://www.sushiro.com.tw/Menu) 抓取菜單資料。

#### Scenario: 成功抓取單一分類
- **WHEN** 使用 agent-browser 導航至菜單頁面並選擇特定分類
- **THEN** 系統應擷取該分類下所有產品的名稱、價格、圖片網址

#### Scenario: 處理次選項切換
- **WHEN** 點擊次選項後未成功切換
- **THEN** 系統應再次點擊以確保切換成功

### Requirement: JSON 輸出格式
系統 SHALL 將每個分類的資料輸出為獨立的 JSON 檔案。

#### Scenario: JSON 結構驗證
- **WHEN** 資料抓取完成
- **THEN** 每個 JSON 檔案 SHALL 包含以下欄位：
  - `name`: 產品名稱（字串）
  - `price`: 價格（數字或字串）
  - `imageUrl`: 原始圖片網址（字串）
  - `localImagePath`: 本機圖片路徑（字串）

#### Scenario: 分類檔案命名
- **WHEN** 輸出 JSON 檔案
- **THEN** 檔案 SHALL 依分類命名：
  - `期間限定.json`
  - `外帶菜單.json`
  - `握壽司.json`
  - `軍艦.json`
  - `卷類.json`
  - `麵類湯類.json`
  - `副餐類.json`
  - `甜點.json`
  - `飲料.json`

### Requirement: 圖片下載
系統 SHALL 下載所有產品圖片至本機端。

#### Scenario: 圖片儲存
- **WHEN** 抓取到產品圖片網址
- **THEN** 系統 SHALL 下載圖片至 `images/` 根目錄
- **AND** 更新對應 JSON 中的 `localImagePath` 欄位

#### Scenario: 圖片命名規則
- **WHEN** 儲存圖片檔案
- **THEN** 檔名 SHALL 使用網站原始名稱（UUID 格式）
- **AND** 同檔名的圖片只保留一份

#### Scenario: 圖片去重
- **WHEN** 多個產品使用相同圖片
- **THEN** 圖片只下載一次
- **AND** 所有對應的 JSON 項目 SHALL 指向同一個本機圖片路徑

