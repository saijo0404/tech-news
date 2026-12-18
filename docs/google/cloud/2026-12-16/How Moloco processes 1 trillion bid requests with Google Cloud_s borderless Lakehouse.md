# How Moloco processes 1 trillion bid requests with Google Cloud's borderless Lakehouse

- **來源**: Google Cloud Blog Data Analytics
- **發布日期**: 2026-12-17
- **原文連結**: https://cloud.google.com/blog/products/data-analytics/moloco-scales-data-pipelines-with-borderless-lakehouse/

## 核心主題
Moloco 透過重新架構數據管道至 Apache Iceberg Lakehouse，結合 Google Cloud 的 borderless Lakehouse 與 serverless 引擎，成功處理每日超過 1 兆次廣告標價請求，並將管道執行時間縮減 65%。

## 關鍵重點
- **解耦儲存與計算**: 透過 Apache Iceberg 將儲存與計算分離，支援 BigQuery、Spark 等多引擎查詢，無需資料移動即可即時查詢。
- **原子化進給管道**: 將 Iceberg 表分區與小時進給時程對齊，確保重啟時不會產生重複記錄，實現 idempotent 處理。
- **性能提升 65%**: 將 Python Dataflow 遷移至 PySpark，並採用 Java UDF、磁盘溢流、自動機器類型 fallback 等四項工程優化，大幅降低記憶體錯誤與計算成本。
- **消除網路 shuffle**: 透過將大表按共用 join key 分桶，啟用 Spark Storage Partitioned Join，避免跨節點資料搬移。
- **AI 代理準備**: Iceberg 標準化 schema 使 AI 代理能同時檢索與查詢資料，為未來自動化資料管道開發奠定基礎。

## 結論
Moloco 的案例證明，透過 borderless Lakehouse 架構，企業可在處理海量高頻數據時，同時獲得高性能、低成本與易擴展的數據平台，並為 AI 自動化開路。

---