# Measure GPU Compute Efficiency at Scale with NVIDIA Tensor Flop Utilization

- **來源**: NVIDIA Developer Blog
- **發布日期**: 2026-12-04
- **原文連結**: https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/

## 核心主題
NVIDIA 推出 Tensor Flop Utilization (TFU) 作為 Model FLOPs Utilization (MFU) 的替換方案，透過 GPU 遥測數據而非工作負載特定的 FLOPs 公式，實現大規模 GPU fleet 的效率監控。

## 關鍵重點
- **TFU 的優勢**：TFU 使用 Tensor Core 活動 (TPA) 與 SM 時鐘比率計算，無需工作負載特定的 FLOPs 公式，可跨大規模 GPU fleet 統一收集，且不受混合精度影響。
- **驗證結果**：在 6,144 顆 GB200 GPU 上的混合精度 MoE 模型預訓練驗證中，TFU 與應用報告的 MFU 平均誤差僅 1%，174 個工作負載相關係數達 0.98。
- **實測數據**：跨 5480 萬 GPU 小時的測量顯示，一般 LLM 訓練平均 TFU 為 17.2%，最佳調優工作負載可達 30-40% TFU。
- **實施方法**：透過 DCGM Exporter 收集 Tensor Core 活動與 SM 時鐘數據，搭配工作負載標籤映射，即可計算 TFU，適用於 Kubernetes、Slurm 等環境。
- **適用範圍**：TFU 適用於所有使用 Tensor Core 的工作負載，包括視覺、語音、多模態、推理與強化學習等，無需維護特定模型公式。

## 結論
Tensor Flop Utilization (TFU) 為大規模 GPU 訓練效率監控提供了更可靠、易於實施的解決方案，解決了傳統 MFU/HFU 在混合精度與大規模 fleet 環境下難以準確計量的問題。透過 DCGM 工具集即可輕鬆部署，幫助開發者更精準地優化 GPU 資源利用。
---
