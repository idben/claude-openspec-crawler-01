## MODIFIED Requirements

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
