# Change: 更新圖片檔名為網站原始名稱

## Why
目前圖片使用中文產品名稱作為檔名並依分類存放於子目錄。為了簡化管理並保持與原始來源的一致性，需要將圖片改為使用網站原始的 UUID 檔名，並統一存放於 `images/` 根目錄。

## What Changes
- 移除 `images/` 下的分類子目錄
- 圖片檔名改用網站原始名稱（UUID 格式，如 `c783b8ec-f898-488c-ac9c-19546d835e0d.png`）
- 同檔名的圖片只保留一份（去重）
- 更新所有 JSON 中的 `localImagePath` 欄位
- `data/` 中的 JSON 檔名維持中文（不變）

## Impact
- Affected specs: `menu-scraper`
- Affected code:
  - `images/` - 重新整理圖片結構
  - `data/*.json` - 更新 `localImagePath` 欄位
