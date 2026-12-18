# PostgreSQL 19 now available on Cloud SQL

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-18
- **原文連結**: https://cloud.google.com/blog/products/databases/postgresql-19-now-available-on-cloud-sql/

## 核心主題
Google Cloud 正式推出 PostgreSQL 19 預覽版，提供五個關鍵領域的改進，包括性能優化、可觀測性、開發者體驗、工具化和安全性。

## 關鍵重點
- **性能改進**：包括自動擴展的 AIO（異步 I/O）、並行自動維護和優先級排序，大幅提升 I/O 密集型工作負載的性能。
- **可觀測性增強**：新增 pg_stat_lock 和 pg_stat_recovery 系統視圖，以及增強的 EXPLAIN ANALYZE，使內部機制診斷更簡單。
- **開發者體驗提升**：支持讀寫一致性、窗口函數增強和上載功能改進，簡化複雜 SQL 查詢。
- **工具化改進**：邏輯複製動態啟用和序列同步，無需重啟伺服器即可啟用邏輯解碼。
- **安全性增強**：MD5 警告和密碼過期預警，鼓勵遷移至 SCRAM-SHA-256 或 IAM 認證。

## 結論
PostgreSQL 19 是強大的發布，專注於動態自動擴展、更智能的背景維護和增強的可觀測性。這些功能直接帶來更高的通量和更輕鬆的管理。建議立即在 Cloud SQL 中創建 PostgreSQL 19 預覽實例以測試這些強大的新功能。

---