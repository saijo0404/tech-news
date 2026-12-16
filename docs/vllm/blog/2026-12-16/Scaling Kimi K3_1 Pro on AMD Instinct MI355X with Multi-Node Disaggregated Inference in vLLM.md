# Scaling Kimi K3.1 Pro on AMD Instinct MI355X with Multi-Node Disaggregated Inference in vLLM

- **來源**: vLLM
- **發布日期**: 2026-12-16
- **原文連結**: https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x

## 核心主題
這篇文章介紹了如何在 AMD Instinct MI355X 上通過多節點分散推理（DI）來擴展 Kimi K3.1 Pro 模型，並實現了總擁有成本（TCO）的顯著提升。

## 關鍵重點
- **多節點推理效能突破**：在 AMD Instinct MI355X 上，多節點分散推理達到 63.1M 總 token/$（2P3D c264），相比單節點 MI355X 提升 21.9% 至 48.4%，1P2D c64 達到 104.5 tok/s/user，1P1D c8 達到 335.3 tok/s/user。
- **四大 TCO 優化策略**：
  1. **右大小 P:D 比例**：根據並發需求調整預填充與解碼的 GPU 比例（1P1D→1P2D→1P3D→1P2D/2P3D）
  2. **主機 DRAM 換取 GPU 重計算**：每節點約 1.8TB 主機 DRAM（2P3D 共 9TB），提供 62.2% 的預填充 token 緩存
  3. **加速預填充並保留 HBM**：消除 TP 集約、使用 MegaMoE EP8、MXFP4 4-bit 量化
  4. **解碼專精化**：針對批次寬度使用 FlyDSL MonoKernels 與 DSpark 融合
- **關鍵技術突破**：
  - **MoRI-IO 手動**：序列分式預填充與複製解碼間切換
  - **DSA 本地前綴跳過**：減少 41% RDMA 寫入量
  - **最短預填充優先（SPF）**：降低等待時間 66.6%
  - **Kimi K3.1 Pro 架構**：2.8T 參數混合 MoE 模型，93 層（1 密集 + 92 MoE）
- **應用成效**：
  - **GSM8K 準確率**：97.88%–98.33%（嚴格匹配）
  - **AgentX 通量**：0 錯誤請求，使用 InferenceX 校準的合成接受曲線

## 結論
通過多節點分散推理架構和四大 TCO 優化策略，vLLM 成功在 AMD MI355X 上實現了更高的效能和更低的總擁有成本，特別適合 AgentX 等多轉代理工作負載。優化整合已上線至 vLLM 主程式（vllm#71832, #71055），完整測試環境已上線 InferenceX PR #5313。

---

*本文為 AMD 提供的免責聲明與商標聲明。資訊以"原樣"提供，AMD 不對內容準確性、完整性或適合性承擔任何責任。*
