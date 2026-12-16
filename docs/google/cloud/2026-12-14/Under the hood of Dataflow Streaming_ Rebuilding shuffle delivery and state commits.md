# Under the hood of Dataflow Streaming: Rebuilding shuffle delivery and state commits

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-15
- **原文連結**: https://cloud.google.com/blog/products/data-analytics/how-dataflow-streaming-engine-rebuilt-shuffle-and-state-commits/

## 核心主題
Google Dataflow Streaming Engine 重構了兩個核心組件：長壽命串列化 RPC 和子分區狀態提交，以減少串列化開銷並降低記憶體峰值。

## 關鍵重點
- **長壽命串列化 RPC**：用少量長壽命雙向串列取代每個包組的獨立 RPC，減少串列化開銷和後端記憶體壓力
- **子分區狀態提交**：將每個鍵空間範圍分割成多個子分區，使慢速鍵只影響其自己的子分區，避免頭部行阻塞
- **改進效益**：降低串列化開銷、記憶體峰值和尾延遲，同時降低 Streaming Engine 資源使用量

## 結論
這些改進已默認啟用，用戶無需修改代碼或配置即可受益。使用資源基於計費並監控熱鍵可以最大化這些改進的效果。
---