# Designing Custom Evaluation Metrics in ADK for NL2SQL Data Agents

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-01
- **原文連結**: https://cloud.google.com/blog/topics/developers-practitioners/designing-custom-evaluation-metrics-in-adk-for-nl2sql-data-agents/

## 核心主題
本文介紹如何在 ADK 中設計和實現自訂評估指標，以解決 NL2SQL 數據代理的評估問題，特別是處理 SQL 結果集的語義等效性評估。

## 關鍵重點
- 內建 ADK 指標過於嚴格，會誤判有效的 SQL 變體，需要自訂指標來處理別名、排列、排序、資料類型/精度及超集問題
- 三層評估架構：結合內建指標（軌跡驗證）、自訂指標（語義等效）與規則基指標（LLM 作為裁判）
- semantic_sql_result_match 指標用於評估 SQL 查詢結果的語義等效性，比較預期結果集與實際結果集
- 自訂指標實施六步驟：標準值正規化→欄位對齊→一對一映射→行哈希→相等性判決
- 測試套件在 nl2sql.evalset.json 中定義，包含用戶提示、預期工具調用、工具回應及參考答案
- 執行方式使用 `adk eval` 命令，可選使用 rubric_based_final_response_quality_v1 進行最終質量評估

## 結論
此方法提供更具域意識的評估，替代脆弱的字串或表格比對，確保數據代理準確可靠。

---