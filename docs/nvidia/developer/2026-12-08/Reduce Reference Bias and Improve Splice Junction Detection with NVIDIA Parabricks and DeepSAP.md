# Reduce Reference Bias and Improve Splice Junction Detection with NVIDIA Parabricks and DeepSAP

- **來源**: NVIDIA Developer Blog
- **發布日期**: 2026-12-08
- **原文連結**: https://developer.nvidia.com/blog/reduce-reference-bias-and-improve-splice-junction-detection-with-nvidia-parabricks-and-deepsap/

## 核心主題
這篇文章介紹了 NVIDIA Parabricks v4.8 如何透過 GPU 加速工具（minimap2、DeepSAP、Giraffe）來改善 RNA-seq 對齊和剪接接點檢測，並減少參考偏倚。

## 關鍵重點
- NVIDIA Parabricks v4.8 透過 GPU 加速 minimap2，實現 1.5 倍速度提升，將 RNA-seq 對齊時間從 15.6 分鐘縮短至 10.17 分鐘
- DeepSAP 模型在剪接接點檢測上達到 0.971 的 F1 分數，可與 STAR 等對齊器結合以提高準確性
- Giraffe v1.75.1 支援 CRAM 輸入輸出格式，並提供 1.1 倍（雙端）至 1.4 倍（單端）的速度提升，有效解決參考偏倚問題
- Parabricks v4.8 新增 BWA-MEM 0.7.17 相容性、Hi-C 支援及 Rubin 支援（CUDA 13.3.1）

## 結論
透過整合 GPU 加速的 Parabricks 工具和 DeepSAP 模型，研究者可以顯著提升 RNA-seq 分析的效率和準確性，同時減少因單一參考基因組造成的偏倚，為精準醫學和生物製藥研發提供更強大的工具。

---