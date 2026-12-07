# How GKE customers use Managed Lustre to keep accelerators busy during AI training and inference

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-05
- **原文連結**: https://cloud.google.com/blog/products/containers-kubernetes/ai-training-and-kv-cache-inference-on-gke-with-managed-lustre/

## 核心主題
企業 AI 使用場景從孤立的模型實驗轉向大規模多節點訓練和長上下文代理推理時，主要瓶頸從原始運算能力轉變為密集資料移動。Google Cloud Managed Lustre 透過提供高效能檔案系統解決此問題，讓 GPU 和 TPU 在 AI 訓練和推理期間保持飽和運作。

## 關鍵重點
- **多節點 AI 訓練優化**：Atlassian 透過 Managed Lustre 取代本地 NVMe SSD，實現 5 倍更高的吞吐量、70% 更好的 GPU 利用率，並將 Spot GPU 預empt 事件後的恢復時間從數小時縮短至 5 分鐘。
- **高速檢查點處理**：Managed Lustre 提供最高 10 TB/s 的線性吞吐量，可跨數千個節點在數秒內寫入或還原多 TB 的模型檢查點，解決了分散式訓練中的資料移動瓶頸。
- **長上下文推理加速**：透過將 KV Cache 離線到 Managed Lustre，建立三層記憶階層（GPU/TPU HBM → 主機 CPU RAM → Managed Lustre），大幅減少重複計算，實現超過 50% 的 TCO 節省和近 60% 的 GPU 小時需求減少。
- **Kubernetes 原生整合**：透過 GKE Managed Lustre CSI 驅動程式，平台團隊可使用標準 Kubernetes StorageClass 和 PersistentVolumeClaim 宣告式地提供和管理 Lustre 儲存，支援 Container-Optimized OS 和 Ubuntu 節點池。
- **Harmonic 案例**：將 Managed Lustre 用作區域熱快取，使數學推理模型的訓練實驗次數增加一倍，檢查點存取速度提升 15 倍，啟動時間減少 50% 以上。

## 結論
Google Cloud Managed Lustre 透過提供單一高速資料平面，解決了 AI 訓練和推理中的資料移動瓶頸，讓企業能夠充分利用 GPU 和 TPU 的運算能力，降低總擁有成本，並提升 AI 工作負載的可靠性和效率。無論是利用 Spot GPU 進行多節點訓練、加速模型權重和檢查點，還是離線長上下文 KV Cache，Managed Lustre 都能為 GKE 集群提供關鍵的效能提升。
---
