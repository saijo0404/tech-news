# Enable Reasoning-Based Robotic Navigation with NVIDIA Alpamayo

- **來源**: NVIDIA Developer Blog
- **發布日期**: 2026-12-03
- **原文連結**: https://developer.nvidia.com/blog/enable-reasoning-based-robotic-navigation-with-nvidia-alpamayo/

## 核心主題
NVIDIA Alpamayo 2 Edge for Robotics 是一個 20 億參數的視覺-語言-行動(VLA)模型，專為機器人導航設計，支援室內與室外環境導航。

## 關鍵重點
- **人形機器人導航**：基於 Unitree G1 示範數據進行監督微調，在 VLN-CE 基準測試中表現最佳，支援最多 4 個相機（前、後、左、右）
- **越野駕駛能力**：支援 quarry 與礦區地形導航，透過 MoE 混合專家架構整合越野專家，在礦工環境中 minADE 降低 67%
- **開發者工具集**：提供 SFT、MoE 訓練配方及加速配方，可參考 NVIDIA Alpamayo Developer Hub 獲取更多資源
- **硬體部署**：可部署於 NVIDIA Jetson Thor 硬體，支援實時推理
- **混合專家模型優勢**：在 TartanDrive 數據集上 minADE 降低 13.0%，在 NVIDIA Physical AI Open Datasets 上 minADE 降低 5.6%，成功平衡道路與非道路準確性

## 結論
NVIDIA Alpamayo 2 Edge for Robotics 通過其 20 億參數的 VLA 模型和混合專家架構，為機器人導航提供了強大的解決方案，特別適合人形機器人導航和越野任務。開發者可以通過提供的 SFT 和 MoE 配方，輕鬆適應特定任務需求。

---