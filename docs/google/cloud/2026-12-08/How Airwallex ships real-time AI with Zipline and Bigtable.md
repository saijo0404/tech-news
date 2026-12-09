# How Airwallex ships real-time AI with Zipline and Bigtable

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-09
- **原文連結**: https://cloud.google.com/blog/products/databases/how-airwallex-ships-real-time-ai-with-zipline-and-bigtable/

## 核心主題
Airwallex 使用 Zipline AI 和 Google Bigtable 構建實時 AI 系統，解決數據餵養模型的問題，實現跨全球區域的實時欺詐和風險模型。

## 關鍵重點
- **統一模型定義**：Zipline AI 基於 Chronon 引擎，讓 ML 團隊只需定義一次模型輸入，即可自動協調訓練和部署，無需維護訓練和生產的獨立實現。
- **實時數據處理**：Bigtable 提供低延遲、水平擴展的 NoSQL 資料庫基礎，儲存預聚合的數據塊（tiles），每日批處理建立歷史基準，流式作業持續更新近期數據。
- **性能優化**：通過預聚合和分塊技術，實現了毫秒級延遲（p99 8-12ms）和低成本擴展，流量突增時只需更新少量狀態而非重播所有事件。
- **快速迭代**：新特徵從概念到訓練模型的時間縮短數週，線上/線下一致性由構建保證，無需額外工程項目。

## 結論
Airwallex 成功在 Google Cloud 上實現了可重用的實時 ML 模式，將模型發布週期大幅縮短，並支持跨全球區域的實時風險決策。Bigtable 作為線上基礎設施，Zipline AI 協調計算和數據交付，為需要歷史上下文和最新活動的活動提供了起點。

---