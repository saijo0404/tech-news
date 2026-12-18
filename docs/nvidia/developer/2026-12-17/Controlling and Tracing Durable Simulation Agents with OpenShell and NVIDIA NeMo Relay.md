# Controlling and Tracing Durable Simulation Agents with OpenShell and NVIDIA NeMo Relay

- **來源**: NVIDIA Developer Blog
- **發布日期**: 2026-12-17
- **原文連結**: https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/

## 核心主題
這篇文章介紹了如何使用 NVIDIA OpenShell、NeMo Relay 和 Isaac Sim 組合，來控制、追蹤和驗證可持續運行的模擬智能體，確保長期運行的 AI 智能體具有安全性、可追蹤性和容錯能力。

## 關鍵重點
- **OpenShell 提供沙盒控制**：運行模型撰寫的代碼，實施政策限制的檔案系統和網絡訪問，防止智能體濫用。
- **NeMo Relay 記錄所有調用**：追蹤每個模型和工具調用，包括重試、回退（如 Nemotron 3 Super 失敗後切換到 Nemotron 3.5 Lightning）和代幣使用情況。
- **Temporal 確保工作流可持續**：將智能體循環運行為 Temporal Workflow，在 Worker 崩潰、沙盒刪除或人工審查暫停後自動恢復。
- **Isaac Sim 獨立驗證場景**：智能體不自評自優，每個步驟生成 OpenUSD 子層，通過物理約束檢查和 Nova Carter 機器人測試來驗證場景。
- **四重可審計記錄**：Temporal 事件歷史、OpenShell 日誌、NeMo Relay 軌跡和 OpenUSD 層共享運行 ID 和沙盒名稱，實現從場景變更追溯到模型調用的完整審計。

## 結論
這是一個完整的智能體運行架構，使開發者能夠安全地運行長期運行的 AI 智能體，確保其操作可被追蹤、可審計，並在遇到失敗或暫停時自動恢復，同時通過獨立驗證機制保證生成場景的物理正確性。

---

最後，建議使用者運行隨附的倉庫佈局示例，體驗完整的審批流程：觸發被拒絕的網絡請求、審批訪問權限、檢視 OpenShell 日誌和 NeMo Relay 軌跡，並在 Isaac Sim 中驗證生成的場景。
