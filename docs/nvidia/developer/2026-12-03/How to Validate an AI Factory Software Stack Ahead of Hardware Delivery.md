# How to Validate an AI Factory Software Stack Ahead of Hardware Delivery

- **來源**: NVIDIA Technical Blog
- **發布日期**: 2026-12-03
- **原文連結**: https://developer.nvidia.com/blog/how-to-validate-an-ai-factory-software-stack-ahead-of-hardware-delivery/

## 核心主題
這篇文章介紹了如何使用 NVIDIA Mokka 模擬 GPU 基礎設施，讓團隊在硬體交付前就能測試 Kubernetes GPU 軟體堆疊，並結合 NVIDIA DSX Air 平台模擬完整的 AI 工廠生態系統。

## 關鍵重點
- **NVIDIA Mokka 功能**：Mokka 是開源專案，能在普通 CPU 節點上模擬 GPU、SuperNIC 和交換機網狀結構，讓軟體堆疊無需 NVIDIA 硬體即可測試。
- **支援八種 GPU 型號**：包含 GB300、H100、B200 等型號，並提供 nvml-mock-ctl 工具可在運行中修改 GPU 狀態無需重新部署。
- **DSX Air 平台整合**：DSX Air 模擬完整的 AI 工廠生態系統，包括 Spectrum-X 網路拓撲、伺服器映像和生態軟體，可與 Mokka 結合測試更大規模集群。
- **四大應用場景**：可重現失敗情境、早期發現規模限制、測試 Day 2 變更、比較設計方案，並支援 CI/CD 自動化測試。
- **測試範例**：可模擬 Xid 錯誤、擴展模擬集群規模、透過 CI 管道測試變更、比較不同 rack 設計等。

## 結論
透過結合 NVIDIA Mokka 與 DSX Air，團隊可在實體基礎設施到位前完成關鍵驗證，大幅降低部署風險並加速生產環境上線。模擬測試雖不能完全取代實體硬體測試，但能顯著提升準備度，讓軟體堆疊在架設時已就緒。

---