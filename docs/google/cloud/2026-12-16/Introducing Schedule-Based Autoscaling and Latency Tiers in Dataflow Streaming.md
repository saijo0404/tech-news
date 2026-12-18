# Introducing Schedule-Based Autoscaling and Latency Tiers in Dataflow Streaming

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-17
- **原文連結**: https://cloud.google.com/blog/products/data-analytics/schedule-based-autoscaling-and-latency-tiers-in-dataflow/

## 核心主題
Google Cloud Dataflow Streaming Engine 推出了基於時間表的自動擴展和延遲等級功能，讓使用者可以主動控制成本與延遲的權衡。

## 關鍵重點
- **延遲等級功能**：提供三種延遲等級（low/medium/high），讓使用者根據工作負載需求選擇合適的處理延遲時間，從近即時處理到可接受較長延遲的場景。
- **基於時間表的自動擴展**：支援透過 cron 排程提前預知流量高峰並主動調整工作員數量，避免延遲並降低閒置成本。
- **內建管理工具**：透過 gcloud 命令直接管理，無需外部 cron 工具，降低營運複雜度並消除重試邏輯。
- **多階段擴展策略**：支援多個重疊擴展排程，透過優先級設定處理複雜的流量模式，如業務高峰與特定事件高峰。

## 結論
這些新功能讓 Dataflow 從被動反應式擴展轉變為使用者意圖驅動的擴展，幫助數據工程團隊在成本與延遲之間取得更好的平衡，特別適合處理可預期的流量高峰或需要成本優化的場景。

---