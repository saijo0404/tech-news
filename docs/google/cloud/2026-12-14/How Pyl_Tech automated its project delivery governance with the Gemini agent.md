# How Pyl.Tech automated its project delivery governance with the Gemini agent

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-15
- **原文連結**: https://cloud.google.com/blog/products/ai-machine-learning/how-pyltech-automated-its-project-delivery-governance-with-the-gemini-agent/

## 核心主題
Pyl.Tech 利用 Google Gemini Agent 整合超過 20 個資料來源，自動化專案交付治理流程，在首三週保護了約 6% 的專案利潤，並節省了工程師主管每週約 8 小時的手動追蹤時間。

## 關鍵重點
- **資料整合**: 連接 HubSpot、CPQ、ERP、BigQuery、Jira 及 Google Workspace 等系統，解決跨系統資料斷層導致的利潤流失問題。
- **自動化工作流**: 從專案啟動到結案，Gemini Agent 自動處理專案追蹤資料夾建立、開會會議排程、每週進度追蹤、里程碑結算及利潤對照等流程。
- **財務安全規範**: 嚴格遵循「Gemini Agent 不進行財務計算」的原則，所有財務計算由 BigQuery 公式與 Python 腳本負責，確保財務準確性與合規性。
- **可重複使用的技能**: 將治理流程編譯為可重複使用的技能（Delivery Skill），搭配定時任務執行，無需額外後端編碼。
- **實際成效**: 首三週保護 6% 專案利潤，每週節省 8 小時人工追蹤時間，並建立未來擴展至其他專案與團隊的基礎架構。

## 結論
Pyl.Tech 的案例證明，透過將現有系統與 Gemini Agent 整合，並將其治理流程編譯為可重複使用的技能，企業可以大幅降低行政成本、提升財務準確性，並為其他團隊提供可複製的自動化範本。

---