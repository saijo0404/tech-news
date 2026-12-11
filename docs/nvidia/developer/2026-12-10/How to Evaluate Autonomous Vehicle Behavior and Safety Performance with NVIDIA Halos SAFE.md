# How to Evaluate Autonomous Vehicle Behavior and Safety Performance with NVIDIA Halos SAFE

- **來源**: developer.nvidia.com/blog
- **發布日期**: 2026-12-10
- **原文連結**: https://developer.nvidia.com/blog/how-to-evaluate-autonomous-vehicle-behavior-and-safety-performance-with-nvidia-halos-safe/

## 核心主題
NVIDIA Halos SAFE 是一個加速自動駕駛驗證的安全評估框架，透過模擬基於 NCAP、DCAS 和 SOTIF 測試套件提升驗證效率。

## 關鍵重點
- **Halos Scenario Transfer**：利用基於 Cosmos 3 的視頻擴散模型與智能體工作流，將真實行車日誌中的危險互動嵌入重建場景，用於壓力測試。
- **Halos Safety Reasoner**：使用視覺語言模型(VLM)分析模擬視頻與日誌，解釋不安全行為、識別接近碰撞事件，並優先級排序供人工審查。
- **Halos Data Science**：結合控制變量技術（如 Sim2Val、X4Val），利用歷史驗證數據和輔助測量數據，通過神經替代表型減少政策性能估計的不確定性，提供更精確的閉環性能評估。

## 結論
此框架可整合至未來 L2++、L3、L4 的安全認證產品中，並提供完整的 Halos SAFE 框架使用指南，包括安裝、數據下載及示例探索。
---