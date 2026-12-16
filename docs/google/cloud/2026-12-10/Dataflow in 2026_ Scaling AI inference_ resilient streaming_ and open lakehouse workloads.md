# Dataflow in 2026: Scaling AI inference, resilient streaming, and open lakehouse workloads

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-11
- **原文連結**: https://cloud.google.com/blog/products/data-analytics/dataflow-in-2026-new-ai-streaming-compute-and-lakehouse-tools/

## 核心主題
Google Cloud Dataflow 在 2026 年推出了一系列新功能，專注於擴展 AI 推理能力、強化串流管道的韌性，以及簡化開放式湖倉庫工作負載。

## 關鍵重點
- **AI 推理與代理工作流擴展**：支援 NVIDIA RTX PRO 6000 Blackwell GPU，可運行 70B+ 參數模型；新增 Pause/Resume 功能讓批次工作可暫停並恢復；支援 ADK 代理直接嵌入 Dataflow 工作。
- **串流管道韌性提升**：推出串流高可用性（自動故障轉移）、急切水位標記推進（解決延遲記錄問題）、基於意圖的自動擴展（可預知流量尖峰）以及更完善的瓶頸檢測與可觀測性。
- **計算效率與靈活性**：支援自動 VM 選擇（優先 4 代 VM）、C4A Arm VM 與 Hyperdisk Balanced 儲存、批次管道推測執行（加速慢任務）。
- **開放式湖倉庫簡化**：支援無代碼導入 Delta Lake 與 Apache Iceberg、CDC 同步、以及串流工作 Managed I/O 自動升級。

## 結論
Dataflow 在 2026 年的更新聚焦於三大方向：AI 工作負載的規模化、串流管道的韌性強化，以及湖倉庫工作負載的簡化，幫助企業更輕鬆地構建和運營大規模資料管道。

---