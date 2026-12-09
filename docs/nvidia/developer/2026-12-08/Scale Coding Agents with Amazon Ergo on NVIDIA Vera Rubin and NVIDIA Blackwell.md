# Scale Coding Agents with Amazon Ergo on NVIDIA Vera Rubin and NVIDIA Blackwell

- **來源**: NVIDIA Technical Blog
- **發布日期**: 2026-12-08
- **原文連結**: https://developer.nvidia.com/blog/scale-coding-agents-with-amazon-ergo-on-nvidia-vera-rubin-and-nvidia-blackwell/

## 核心主題
Amazon Ergo 是一個專為軟體工程和長期代理工作流設計的開源模型，在 NVIDIA Vera Rubin 平台上提供卓越的推理性能。

## 關鍵重點
- Amazon Ergo 是 1.1 兆參數的混合專家模型，每 token 550 億活躍參數，上下文窗口達 100 萬 token，支援混合滑動窗口和全局注意力機制
- 在 Vera Rubin NVL72 上，Ergo 每 GPU 每秒可處理 89,500 token，比 GB300 NVL72 快 10 倍，每美元 token 數量多 6 倍
- NVIDIA 與 RadixArk 和 SGLang 團隊合作優化推理，使用 DSpark 猜測解碼、MegaMoE 融合核和 KV 感知的 Dynamo 路由來提升性能
- 支援 SGLang 和 vLLM 部署，提供 NVIDIA SGLang Model-Free NIM 容器，並有 NeMo AutoModel、NeMo RL 和 RadixArk Miles/SkyRL 框架支援後訓練

## 結論
Amazon Ergo 是專為編碼代理設計的開源模型，在 NVIDIA Vera Rubin 平台上提供卓越的推理性能，並提供多種部署選項，包括 SGLang、vLLM 和 Model-Free NIM 容器，適合需要長期上下文處理的軟體工程自動化任務。
---
