# Ray on GKE observability: Comprehensive logs, events, and TPU traces for Ray on GKE

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-01
- **原文連結**: https://cloud.google.com/blog/products/containers-kubernetes/ray-on-gke-observability-logs-events-and-tpu-traces/

## 核心主題
這篇文章介紹了 Google Cloud 與 Anyscale 合作，為 Ray 在 GKE 上提供的四項可觀測性改進，讓 ML 工程師能在 Ray Dashboard 中直接查看 Kubernetes 平台事件、節點硬體故障、TPU 追蹤以及結構化日誌。

## 關鍵重點
- **Kubernetes 平台事件整合**: Ray Dashboard 新增 Platform Events 功能，可在同一介面查看 Pod 排程、被驅逐和記憶體不足等事件，無需切換到 kubectl。
- **節點與硬體故障前傳**: KubeRay 1.8 新增節點事件前傳功能，將 GPU 錯誤等節層級故障自動關聯到受影響的 Ray 工作負載。
- **TPU 即時追蹤**: Ray 2.57 支援透過 Dashboard API 即時捕捉 JAX 訓練任務的 XLA 追蹤，無需重新部署或進入 Pod。
- **結構化 Ray 日誌**: GKE 1.37.1 後版本預設以結構化 JSON 格式輸出 Ray 日誌，支援按 job_id、actor_id 等欄位查詢，並保留多行錯誤訊息。

## 結論
這些更新將 Ray 應用層與 Kubernetes 及硬體層緊密連接，讓 ML 工程師能更快定位問題根源——無論是 Python 程式碼、Kubernetes 排程還是硬體故障。啟用 Ray Operator 加載並開啟平台事件與結構化日誌即可開始使用。
---
