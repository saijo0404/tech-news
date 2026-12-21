# Run Any Inference Engine in Its Own Container with a More Modular Dynamo

- **來源**: NVIDIA Developer Blog
- **發布日期**: 2026-12-18
- **原文連結**: https://developer.nvidia.com/blog/run-any-inference-engine-in-its-own-container-with-a-more-modular-dynamo/

## 核心主題
NVIDIA Dynamo 1.8.0 引入側載部署選項，讓推理引擎容器在 Kubernetes 中獨立運行，透過穩定的 gRPC 介面與 Dynamo 通信，並使用 Rust 側載消除 Python GIL 瓶頸。

## 關鍵重點
- 側載部署讓推理引擎容器獨立運行，透過穩定的 gRPC 介面與 Dynamo 通信，無需依賴特定 Dynamo 版本
- Rust 側載消除 Python GIL 瓶頸，在高併發情況下可跨多個 CPU 核心處理請求
- 在 NVIDIA GB200 NVL72 上的 AgentX 測試中，側載在高併發情況下比內置後端多產生 20% 的 token，且每請求僅增加 2ms 延遲

## 結論
Dynamo 側載提供了更模組化、更可靠的部署方式，讓團隊可以獨立升級 Dynamo 和推理引擎，並在高併發場景下獲得更好的性能表現。
---