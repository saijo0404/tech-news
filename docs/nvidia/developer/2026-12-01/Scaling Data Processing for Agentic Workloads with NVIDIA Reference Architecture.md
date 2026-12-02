# Scaling Data Processing for Agentic Workloads with NVIDIA Reference Architecture

- **來源**: NVIDIA Technical Blog
- **發布日期**: 2026-12-01
- **原文連結**: https://developer.nvidia.com/blog/scaling-data-processing-for-agentic-workloads-with-nvidia-reference-architecture/

## 核心主題
NVIDIA Reference Architecture 透過整合 Vera RTX PRO 伺服器與 Vera CPU 系統，優化數據處理全鏈路，以支援代理工作負載的擴展需求。

## 關鍵重點
- 將存儲與計算流量移至 Scale-out 網絡，利用 Spectrum-X 以太網提供每 GPU 高達 50 GB/s 的帶寬，解決傳統架構在 Scale-in 網絡的瓶頸。
- 採用 CUDA-X 庫（如 cuDF、cuVS）與開源工具整合，加速 SQL、向量索引及相似性搜索等任務。
- 提供兩種計算配置：Vera RTX PRO RA（最高性能）與 Vera CPU RA（高單核性能），並與生態系統合作伙伴共同設計存儲解決方案。

## 結論
此架構透過優化存儲、網絡與計算資源的協同，幫助企業快速部署數據處理平台，無需重構現有基礎設施即可提升代理工作負載的性能。
---