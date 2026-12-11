# How to make your agentic workloads in BigQuery cost-effective with fluid scaling

- **來源**: Google Cloud Blog Data Analytics
- **發布日期**: 2026-12-11
- **原文連結**: https://cloud.google.com/blog/products/data-analytics/bigquery-fluid-scaling/

## 核心主題
BigQuery 透過流式擴展 (fluid scaling) 技術，使 AI 代理工作負載能更經濟高效地運行，解決傳統自動擴展在動態工作負載下的限制。

## 關鍵重點
- 傳統自動擴展基於 60 秒最小計費週期，導致 AI 代理工作負載在短暫閒置時產生浪費，而 BigQuery 流式擴展提供每秒計費，無需冷啟動延遲
- 客戶案例顯示採用流式擴展後，每日計算成本降低約 44%，每日槽位小時數減少約 32%，價格效能提升達 34%
- 企業可透過隔離延遲敏感型工作負載、提高自動擴展上限，實現 AI 代理工作負載的即時彈性擴展，無需妥協成本與效能

## 結論
BigQuery 流式擴展讓企業能無縫擴展 AI 代理工作負載，透過每秒計費與即時擴展縮放，實現成本與效能的最佳平衡，無需為工作負載波動支付昂貴費用。
---