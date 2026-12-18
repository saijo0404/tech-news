# Flexible Floating Point Precision and Analysis in CCCL

- **來源**: NVIDIA Technical Blog
- **發布日期**: 2026-12-17
- **原文連結**: https://developer.nvidia.com/blog/flexible-floating-point-precision-and-analysis-in-cccl/

## 核心主題
CCCL 引入新的浮點類型以平衡精度與效能，提供 float-float、double-double 和整數基 FP64 模擬等選項，讓開發者能根據工作負載需求在精度與效能之間取得最佳平衡。

## 關鍵重點
- **float-float**：使用兩個 FP32 數值，提供約 14 位小數精度，在 RTX PRO 6000 Blackwell 上可獲得 2-5 倍速度提升，cuEST 報告 VV10 能量計算有 4.5 倍端到端速度提升
- **double-double**：使用兩個 FP64 數值，提供約 31 位小數精度，是軟體 FP128 的低成本替代方案，當 FP64 範圍足夠時成本更低
- **整數基 FP64 模擬**：將運算移至整數單元，Black-Scholes 基準測試中比原生 FP64 提升 26%，同時保持數學函數在原生 double
- **分析工具**：cuda::fp_custom 和 cuda::fpmp2_stat 讓開發者能根據應用錯誤容忍度獨立調整精度與指數範圍

## 結論
這些 header-only 類型支援運算運算符，可直接編譯至 CCCL GitHub 主分支，無需額外庫建置步驟。開發者應根據計算需求選擇合適類型，並使用代表輸入檢查精度，在目標 GPU 上進行基準測試。

---

*本文摘要基於 NVIDIA Technical Blog 文章，AI-generated content may summarize information incompletely. Verify important information.*
