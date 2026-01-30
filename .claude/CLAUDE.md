# 專案開發原則

1. Populate your project context:
   "Please read openspec/project.md and help me fill it out
    with details about my project, tech stack, and conventions"

2. Create your first change proposal:
   "I want to add [YOUR FEATURE HERE]. Please create an
    OpenSpec change proposal for this feature"

3. Learn the OpenSpec workflow:
   "Please explain the OpenSpec workflow from openspec/AGENTS.md
    and how I should work with you on this project"

## UI 設計
- 清爽專業設計：使用 Shoelace 統一 UI 風格，遵循現代網頁設計原則，保持界面簡潔專業

## 技術原則
- 使用簡單易用的開發語言，避免直接套用複雜的框架，使用多 agents 並行處理任務
- 復用既有資源：優先使用既有文件和組件，避免重複建立相似功能，禁止製造一次性文件浪費資源與 token
- 高效 Token 使用：避免重複說明，專注核心功能實現和問題解決

## 品質要求
- 階段性提交：每個完整階段進行 commit 和 README 更新
- 完整測試驗證：系統必須完整測試後才提供給用戶，確保功能正常運行

## 安全合規
- 設計架構與功能必須完整符合 ISO27001:2022，並注意機敏資料不得上傳
