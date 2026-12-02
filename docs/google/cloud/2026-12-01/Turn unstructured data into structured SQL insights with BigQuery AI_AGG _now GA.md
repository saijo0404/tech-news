# Turn unstructured data into structured SQL insights with BigQuery AI.AGG (now GA)

- **來源**: Google Cloud Blog Data Analytics
- **發布日期**: 2026-12-02
- **原文連結**: https://cloud.google.com/blog/products/data-analytics/extract-structured-insights-from-across-entire-tables-of-unstructured-data-with-bigquery-ai/

## 核心主題
BigQuery AI.AGG() 功能已正式上線通用可用性 (GA)，支援將非結構化數據轉換為結構化 SQL 輸出，並新增 custom structured output 支援。

## 關鍵重點
- **AI.AGG() 功能上線 GA**：數據團隊可透過 SQL 直接處理百萬行非結構化文本和多模態數據，無需建立自訂應用管道。
- **新增 output_schema 參數**：取代先前返回段落摘要的方式，現在可自動格式化模型回應以匹配精確結構，返回可立即查詢的字段（如 text、numbers、booleans 或 lists）。
- **支援多種自動化場景**：包括自動化錯誤報告和工單去重、準備就緒的反饋分析、AI 代理和聊天機器人質量監控、應用日誌和事件分發，以及電商目錄和多模態分析。
- **最佳實踐建議**：標記必要字段、在提示中包含快速示例、保持字段格式規則、以及設定列表限制以確保結果質量。

## 結論
隨著 AI.AGG() 正式上線 GA、結構化輸出支援以及基於 token 的成本管理控制，數據團隊現在擁有所有必要工具，可在生產環境中可靠地運行 AI 驅動的聚合。

---