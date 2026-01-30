# Change: 抓取壽司郎菜單資料並整理成 JSON

## Why
需要從壽司郎台灣官網 (https://www.sushiro.com.tw/Menu) 擷取完整菜單資料，包含產品名稱、價格、圖片等資訊，並依分類整理成結構化的 JSON 檔案，同時將圖片下載至本機保存。

## What Changes
- 使用 `agent-browser` skill 進行網頁自動化操作
- 抓取各分類的菜單項目（名稱、價格、圖片網址）
- 將圖片下載至本機端
- 依照 9 個分類輸出獨立的 JSON 檔案：
  1. 期間限定
  2. 外帶菜單
  3. 握壽司
  4. 軍艦
  5. 卷類
  6. 麵類・湯類
  7. 副餐類
  8. 甜點
  9. 飲料

## Impact
- Affected specs: `menu-scraper`（新增）
- Affected code:
  - `data/` - 輸出的 JSON 檔案
  - `images/` - 下載的圖片檔案
- 注意事項：次選項切換可能需要點擊兩次
