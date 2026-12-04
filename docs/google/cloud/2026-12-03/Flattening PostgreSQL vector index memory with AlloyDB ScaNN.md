# Flattening PostgreSQL vector index memory with AlloyDB ScaNN

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-04
- **原文連結**: https://cloud.google.com/blog/products/databases/alloydb-scann-index-automatic-vector-compression/

## 核心主題
AlloyDB ScaNN 索引透過內建向量壓縮技術，自動縮減 PostgreSQL 向量索引的記憶體佔用，使團隊能直接處理大規模高維度數據集，無需外部預處理管道。

## 關鍵重點
- **記憶體壓縮技術**：AlloyDB ScaNN 索引在建立時自動應用主成分分析 (PCA) 降維與量化 (如 SQ8 量化)，將 1536 維浮點向量壓縮至 256 維 8 位元整數，記憶體需求降低 24 倍。
- **消除記憶體瓶頸**：相比原始數據，5000 萬向量從 286 GB 降至 11.92 GB，10 億向量從 5.59 TB 降至 238 GB，大幅降低基礎設施成本。
- **保留數據忠實度**：原始高精度嵌入仍完整儲存於表中，用於精確重排序，同時索引使用壓縮表示，無需犧牲準確性。
- **性能提升**：相比標準 PostgreSQL HNSW，ScaNN 索引提供最高 6 倍更快的向量查詢、10 倍更快的過濾向量搜尋、16 倍更快的索引建立，且記憶體使用量降低 4 倍。
- **支援大規模數據集**：可支援超過 100 億向量，提供 <= 51ms P95 延遲率（95% 召回率）。

## 結論
AlloyDB ScaNN 索引透過內建向量壓縮技術，解決了向量資料庫在擴展時面臨的記憶體瓶頸問題，使企業能直接部署大規模 AI 工作負載，無需過度配置硬體或維護外部預處理管道。

---