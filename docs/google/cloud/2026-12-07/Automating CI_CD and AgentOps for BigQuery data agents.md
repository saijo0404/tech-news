# How to build CI/CD pipelines for BigQuery data agents

- **來源**: Google Cloud Blog Data Analytics
- **發布日期**: 2026-12-08
- **原文連結**: https://cloud.google.com/blog/products/data-analytics/how-to-build-cicd-pipelines-for-bigquery-data-agents/

## 核心主題
這篇文章介紹了如何將無代碼的 BigQuery 數據代理（data agents）包裝在自動化持續整合與持續交付（CI/CD）管道中，使企業能夠將這些代理安全地部署到生產環境。

## 關鍵重點
- **將無代碼代理視為代碼**：透過將代理配置以宣告式形式存儲在 Git 中，並搭配 Cloud Build 觸發器，實現自動化驗證、環境升級和發現註冊。
- **版本控制代理配置**：使用 Python 腳本從開發專案中導出代理配置為 JSON 檔案，並提交到 Git 倉庫，提供版本歷史、同行審查和一键回滾能力。
- **跨環境代理升級**：當合併拉取請求時，Cloud Build 觸發部署管道，讀取版本化配置檔案，保留代理系統指令和語義元數據，並將 BigQuery 表引用從來源專案重映射到目標專案。
- **維護跨環境模式一致性**：代理創建或更新時，Conversational Analytics API 會驗證引用的 BigQuery 表是否在目標專案中存在。
- **在代理註冊中註冊代理**：部署後，CI/CD 管道自動獲取代理的代理到代理（A2A）卡片，並將其註冊到代理註冊表，使其可被 Gemini 和任何使用 ADK 構建的自定義代理發現。
- **規範化 A2A 傳輸協議**：將卡片中的 preferredTransport 設置為 "HTTP+JSON"，以確保標準 A2A 客戶端可以連接而無協議不匹配。
- **協調多代理工作流程**：一旦新部署的數據代理在代理註冊中註冊，任何中央協調器（如 Gemini 或自定義 ADK 代理）都可以動態發現並調用它。
- **配置 IAM 角色以實現自動化**：授予 CI/CD 服務賬戶（如 Cloud Build 服務賬戶）所需的 IAM 角色，包括 roles/geminidataanalytics.admin、roles/agentregistry.admin 等。

## 結論
通過將無代碼 BigQuery 數據代理導入自動化的 Git 和 Cloud Build 工作流程，您的團隊可以獲得快速構建代碼代理的速度，同時擁有企業級代理運作的版本控制、同行審查和環境隔離。

---