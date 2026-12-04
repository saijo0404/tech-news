# Announcing GKE self-service scaling to 5,000 nodes, in five minutes or less

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-04
- **原文連結**: https://cloud.google.com/blog/products/containers-kubernetes/fast-self-service-gke-scaling-to-5000-nodes/

## 核心主題
Google Kubernetes Engine (GKE) 現在支援自服務擴展至 5,000 個節點，無需提交支援工單，且可在五分鐘內完成擴展。

## 關鍵重點
- **預測性控制平面 sizing**：GKE 現在使用八天滾動歷史規模窗口來調整控制平面虛擬機器大小，確保尖峰工作負載能立即擴展，無需預先請求或支援工單。
- **高 Pod 吞吐量預設啟用**：當 GKE 集群超過 1,000 節點時，高 Pod 吞吐量配置自動啟用，消除了排程延遲和 API 伺服器限制，無需人工介入。
- **HPC 和批處理工作負載的擴展速度**：通過優化集群自動擴展器響應速度和節點供養速度，用戶可以輕鬆地在五分鐘內擴展至 5,000 節點，滿足高性能計算和大型批處理工作負載的需求。

## 結論
Google Cloud 通過移除對大規模擴展的手動門檻，使企業能夠更靈活地管理 GKE 集群，特別適合需要快速擴展和收縮的工作負載場景，如每日金融風險模擬、大規模機器學習推理推理以及大規模基因組數據集處理。

---