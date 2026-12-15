# Security intelligence: How Thales builds attack stories with BigQuery Graph and Gemini

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-12
- **原文連結**: https://cloud.google.com/blog/topics/partners/how-thales-builds-attack-stories-with-bigquery-graph-and-gemini/

## 核心主題
Thales 利用 BigQuery Graph 和 Gemini 將分散的安全警報整合為完整的攻擊故事，幫助安全團隊克服警報疲勞，更有效地識別和追蹤跨多個實體的協調攻擊。

## 關鍵重點
- **分散警報的痛點**: 現代攻擊者快速切換目標，導致安全警報碎片化，難以識別關聯的攻擊模式。
- **BigQuery Graph 的優勢**: 無需 ETL 即可直接在 BigQuery 上建立屬性圖，支援多跳查詢和圖算法（如 PageRank、社群檢測），解決傳統 SQL 無法處理複雜關聯的問題。
- **四步驟攻擊故事建構**: 
  1. 使用 GQL 進行模式匹配，跨實體類型（使用者、IP、工具）統一檢測
  2. 透過圖遍歷連接事件並進行逆向調查，揭露早期偵測活動
  3. 視覺化完整攻擊時間軸，從發現到加密的完整脈絡
  4. 利用 BigQuery Graph 圖算法自動分群，並用 Gemini 總結攻擊故事
- **跨產業應用**: 此模式可擴展至詐欺偵測、供應鏈管理、保險核賠、電信安全及 AI 代理可觀測性等多種場景。

## 結論
透過將安全 telemetry 建模為屬性圖並結合 Gemini 的自然語言能力，Thales 成功將數百萬分散警報轉化為可行動的威脅故事，為安全團隊提供可擴展的威脅智慧框架，並為其他產業提供可複製的圖智慧解決方案藍圖。
---