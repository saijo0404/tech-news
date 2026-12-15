# Under the hood of Dataflow Streaming: Rebuilding shuffle delivery and state commits

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-15
- **原文連結**: https://cloud.google.com/blog/products/data-analytics/how-dataflow-streaming-engine-rebuilt-shuffle-and-state-commits/

## 核心主題
Google Dataflow Streaming Engine 重構了兩個核心組件：長壽命串列化 RPC 和子分區狀態提交，以減少串列化開銷、降低記憶體峰值並降低尾延遲。

## 關鍵重點
- **長壽命串列化 RPC**：用少量長壽命雙向串列取代每個包組的獨立 RPC，減少串列化開銷、降低記憶體峰值並改善延遲。
- **子分區狀態提交**：將每個鍵空間範圍分割成多個子分區，使慢速鍵只影響其自己的子分區，避免頭部行阻塞。
- 這些改進默認已啟用，無需修改程式碼或配置，可透過資源基礎計費直接降低 SECU 費用。

## 結論
這些架構改進默認已啟用於 Streaming Engine 管道，透過減少串列化開銷和隔離慢速鍵，幫助降低延遲和資源使用，特別適合大型管道和存在鍵偏斜的工作負載。
---