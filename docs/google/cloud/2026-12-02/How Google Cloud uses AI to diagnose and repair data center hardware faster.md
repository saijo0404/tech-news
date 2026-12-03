# How Google Cloud uses AI to diagnose and repair data center hardware faster

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-03
- **原文連結**: https://cloud.google.com/blog/topics/ai-infrastructure/how-google-cloud-uses-ai-to-diagnose-and-repair-hardware-faster/

## 核心主題
Google Cloud 開發了名為 HardwareDx 的 AI 系統，利用圖神經網絡和大型語言模型來自動診斷和修復數據中心硬體故障，顯著縮短了 QA 交付時間和現場維修時間。

## 關鍵重點
- **HardwareDx 系統架構**：使用圖神經網絡 (GNN) 和大型語言模型 (LLM) 將伺服器托盤建模為圖，每個硬體組件成為節點，通過邊連接。系統能將故障準確率超過 95%。
- **顯著性能提升**：在 NVIDIA H100 GPU 上縮短 QA 交付時間 28.3%，在 Google Cloud TPU 上縮短 25.1%；現場維修時間分別縮短 18.3% 和 16.1%。
- **解決多部件故障**：能識別並修復複雜的多部件故障，例如兩個缺失 GPU 的情況，通過分析 PCIe 鏈路來定位問題根源。
- **跨平台通用性**：使用通用圖格式和 LLM 日志嵌入，使系統能跨不同硬體平台（如 TPU 和 GPU）工作，無需為每個新芯片世代重新訓練。
- **加速新芯片導入**：通過預訓練和微調，新芯片世代上線後的 AI 診斷系統準備時間從 4 個月縮短至 1-2 個月。

## 結論
HardwareDx 系統通過將硬體故障診斷從基於規則的手動流程轉變為 AI 自動化流程，大幅提升了 Google Cloud 的 AI 基礎設施可靠性和效率，為快速擴展的 ML 計算集群提供了關鍵支持。
---
