# Bridge app-to-network diagnostics with Network Services Monitoring

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-02
- **原文連結**: https://cloud.google.com/blog/products/networking/network-services-monitoring-gke-network-diagnostics/

## 核心主題
Google Cloud 推出 Network Services Monitoring 預覽版，透過 GKE ambient networking 整合應用層與網路層監控，讓服務擁有者與網路團隊能在同一視圖下進行故障排除。

## 關鍵重點
- **內建 L4 訊號**：提供透過流量、延遲、連線數與錯誤率等網路指標，符合 OpenTelemetry 規範，無需安裝代理程式或修改程式碼。
- **一跳依賴圖**：視覺化上/下游依賴關係，識別主要使用者並隔離錯誤爆發，支援 App Hub 應用上下文。
- **預設警報**：可快速設定網路監控警報，並支援 VPC Flow Logs 深入分析特定服務流量。
- **共享監控視圖**：服務擁有者、網路管理員、平台運營員與 SRE 可從同一視圖監控效能、可靠性與成本。

## 結論
Network Services Monitoring 透過整合應用上下文與網路指標，簡化 GKE 環境中的故障排除流程，讓不同團隊能在同一平台上協同解決問題，提升監控效率與準確性。

---