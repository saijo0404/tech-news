# NVIDIA Aerial Sense: Unlocking High-Fidelity Sensing in Cellular Networks

- **來源**: NVIDIA Technical Blog
- **發布日期**: 2026-12-01
- **原文連結**: https://developer.nvidia.com/blog/nvidia-aerial-sense-unlocking-high-fidelity-sensing-in-cellular-networks/

## 核心主題
NVIDIA Aerial Sense 是一個開放式平台，結合無線電數據存取、GPU 加速訊號處理和 AI 感測演算法，將 AI-RAN 基礎設施轉化為高保真感測平台，使 5G 網路具備感測能力。

## 關鍵重點
- **四個開發者入口點**：提供 UE 感測（uApp 框架）、DU 感測（dApp 框架+E3 介面）、多模式感測（RF 與攝影機/EO/IR 數據融合）和 RU 感測（原始時域 IQ 樣本存取）。
- **GPU 加速處理效能**：在 NVIDIA DGX Spark 上每張範圍-多普勒地圖處理約 2.4ms（比 CPU 快 11 倍），在 NVIDIA GH200 Grace Hopper Superchip 上約 1.6ms（比 CPU 快 17 倍）。
- **NeuralMTI 演算法優勢**：在 NVIDIA Aerial ISAC SDK 1.1 中，檢測準確性提升 41.2%，誤報減少 60.7%，雜訊功率降低 85 倍，優於傳統 ISAC 方法。
- **數據集與工具支援**：dApp 框架捕捉的 ISAC 數據集已公開於 Hugging Face，可透過 E3 Agent Standalone 重播；NVIDIA Aerial Omniverse Digital Twin 支援實時 DU 和 UE 工作負載評估。

## 結論
NVIDIA Aerial Sense 為開發者提供了完整的工具鏈，包括感測應用開發、數據集和數字孿生模擬，可加速 5G/6G 感測應用的開發與部署，減少對專用感測硬件的依賴。
---
