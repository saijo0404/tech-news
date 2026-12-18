# Put chaos on a schedule: Automating fault experiments with Cloud Workflows

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-18
- **原文連結**: https://cloud.google.com/blog/products/devops-sre/automate-fault-experiments-with-cloud-workflows/

## 核心主題
這篇文章介紹了如何使用 Google Cloud Workflows 自動化故障實驗，將混沌工程從一次性驗證轉變為定期自動化測試，以應對系統變化導致的韌性漂移問題。

## 關鍵重點
- **韌性漂移問題**：隨著系統不斷變更（如新代碼部署、連線池調整、微服務依賴新增），過去驗證過的故障實驗可能不再適用，需要定期自動化測試來持續驗證系統韌性。
- **自動化實驗需要電路斷開器**：自動化故障實驗需要自動監控指標並在違反 SLO 時立即中止實驗，避免無監督的風險，確保錯誤預算不受損耗。
- **五階段生命週期**：Cloud Workflows 提供五階段自動化實驗流程，包括實驗前穩態驗證、故障注入、持續監控、自動回滾和實驗後恢復驗證，確保實驗安全與完整性。
- **四項原生服務協同**：Cloud Scheduler、Cloud Fault Injection Testing、Cloud Monitoring 和 Cloud Workflows 四項服務協同工作，無需管理專門的混沌實驗執行器，簡化實施複雜度。
- **最佳實踐建議**：實驗前驗證穩態、設定錯誤預算相關的停止閾值、配合排他時間窗口（避免高峰時段），並驗證頂層結構前提條件與最小權限 IAM 設定。

## 結論
透過將混沌實驗自動化並定期執行，團隊可以在不犧牲敏捷性的前提下，持續驗證災難復原計劃的有效性，確保系統隨著代碼和配置變化仍能保持韌性。建議從單一假設開始，在預生產環境中實施五階段 Cloud Workflow，逐步擴展至關鍵工作負載。

---