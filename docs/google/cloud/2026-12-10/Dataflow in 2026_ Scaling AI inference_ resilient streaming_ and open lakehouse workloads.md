# Dataflow in 2026: Scaling AI inference, resilient streaming, and open lakehouse workloads

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-11
- **原文連結**: https://cloud.google.com/blog/products/data-analytics/dataflow-in-2026-new-ai-streaming-compute-and-lakehouse-tools/

## 核心主題
Google Dataflow 在 2026 年推出了一系列新功能，專注於擴展 AI 推理能力、強化串流管道的韌性，以及簡化開放式湖倉庫工作負載。

## 關鍵重點
- **AI 推理與代理工作流擴展**：支援 NVIDIA RTX PRO 6000 Blackwell GPU，可運行 70B+ 參數模型；新增 Pause/Resume 功能讓批次工作可暫停並恢復；整合 Agent Development Kit (ADK) 讓輕量模型可預篩選事件。
- **串流管道韌性提升**：推出串流高可用性功能，自動從單區失敗切換；新增急切水位標記推進，解決延遲記錄問題；導入基於意圖的自動縮放，可預先調整資源分配。
- **開放式湖倉庫簡化**：支援無代碼導入 Delta Lake 和 Apache Iceberg 表；提供管理式 I/O 滾動升級，讓長期工作流自動更新支援的連接器。
- **效能與成本優化**：導入自動 VM 選擇，優先使用第 4 世代 VM；支援 Arm 架構 C4A VM 和 Hyperdisk Balanced 儲存；批次管道加入推測執行，加速慢任務完成。

## 結論
Dataflow 在 2026 年的更新大幅提升了 AI 推理能力、串流管道韌性和湖倉庫工作負載的易用性，幫助企業更輕鬆地構建和運行大規模資料管道。
---

檔案已成功儲存至指定路徑。