# Security intelligence: How Thales builds attack stories with BigQuery Graph and Gemini

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-12
- **原文連結**: https://cloud.google.com/blog/topics/partners/how-thales-builds-attack-stories-with-bigquery-graph-and-gemini/

## 核心主題
Thales 利用 BigQuery Graph 和 Gemini 將分散的安全警報整合為完整的攻擊故事，幫助安全團隊克服警報疲勞，更有效地識別和追蹤攻擊模式。

## 關鍵重點
- **分散的警報難以追蹤**: 傳統方式下，每個警報被視為獨立事件，導致攻擊者跨多個帳戶、IP 和工具的行為難以被識別為單一攻擊。
- **BigQuery Graph 解決關聯問題**: 通過將安全數據建模為屬性圖，BigQuery Graph 允許快速進行多跳遍歷，在幾秒鐘內識別出跨實體的攻擊鏈。
- **無需 ETL 即可建立圖模型**: 直接在現有 BigQuery 表上定義屬性圖，無需數據導出或同步管道，保持數據一致性和治理。
- **Gemini 提供自然語言洞察**: 將圖分析結果與 Gemini 模型結合，自動分類攻擊類型並生成可行動的威脅敘述。
- **實例應用**: 14 天攻擊案例中，從第一天發現異常登入到第十四天加密敏感文件，BigQuery Graph 將這些分散事件連接到單一攻擊故事。

## 結論
Thales 的案例展示了如何將大規模安全數據轉化為可操作的威脅情報。通過結合 BigQuery Graph 的圖算法和 Gemini 的自然語言能力，組織可以從海量警報中識別出真正的攻擊模式，從而縮短調查時間並提高安全響應效率。這種方法具有可擴展性，可應用於反詐欺、供應鏈管理等其他場景。
---
