# 網頁資料抓取測試專案

本專案用於測試 Claude Code 與 OpenSpec 工作流程，透過實際的網頁資料抓取任務來驗證 AI 輔助開發的效能與準確性。

## 專案目的

- 測試 Claude Code 的程式碼生成與任務執行能力
- 驗證 OpenSpec 提案流程的可行性
- 實作網頁自動化資料抓取（使用 agent-browser skill）

## 資料內容

### 菜單分類

本資料集依照來源網站分類，整理為 9 份獨立的 JSON 檔案：

| 檔案名稱 | 說明 |
|---------|------|
| `期間限定.json` | 期間限定商品 |
| `外帶菜單.json` | 外帶專用餐點 |
| `握壽司.json` | 握壽司類 |
| `軍艦.json` | 軍艦類 |
| `卷類.json` | 卷類 |
| `麵類湯類.json` | 麵類與湯類 |
| `副餐類.json` | 副餐類 |
| `甜點.json` | 甜點類 |
| `飲料.json` | 飲料類 |

### 資料格式

每個 JSON 檔案包含產品陣列，每筆資料結構如下：

```json
{
  "name": "產品名稱",
  "price": "40元",
  "imageUrl": "https://example.com/image.png",
  "localImagePath": "images/image.png"
}
```

| 欄位 | 說明 |
|------|------|
| `name` | 產品名稱 |
| `price` | 價格（含單位） |
| `imageUrl` | 原始圖片網址 |
| `localImagePath` | 本地圖片路徑 |

### 圖片資源

- 所有產品圖片皆已下載至 `images/` 資料夾
- 圖片使用網站原始檔名（UUID 格式）
- 共計 233 張圖片

## 目錄結構

```
.
├── README.md
├── data/
│   ├── 期間限定.json
│   ├── 外帶菜單.json
│   ├── 握壽司.json
│   ├── 軍艦.json
│   ├── 卷類.json
│   ├── 麵類湯類.json
│   ├── 副餐類.json
│   ├── 甜點.json
│   └── 飲料.json
├── images/
│   └── *.png
└── openspec/
    └── changes/
        └── archive/
```

## 測試工具

- **Claude Code**：AI 輔助程式碼生成與任務執行
- **OpenSpec**：變更提案與規格管理流程
- **agent-browser**：網頁自動化操作 skill

## 測試日期

2026-01-30
