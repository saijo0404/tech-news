# From Requests to Programs: Agent-Aware Scheduling in vLLM-Router

- **來源**: vllm.ai
- **發布日期**: 2026-12-28
- **原文連結**: https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling

## 核心主題
vLLM-Router 透過代理感知的多輪程序調度優化代理推理效能，解決即使前綴緩存命中率達 95% 仍存在的延遲問題。

## 關鍵重點
- **代理感知的多輪程序調度**：將多輪代理程序作為整體進行調度，而非個別請求，解決前綴重複 tokenization 造成的 CPU 瓶頸。
- **TTFT 延遲顯著降低**：實驗平均延遲從 19.58 秒降至 14.14 秒，客戶端平均提前 5.58 秒收到首 token。
- **會話附著性 (Session Affinity)**：保持程序在同一副本以減少 KV 重計算，提升資源分配效率。
- **KV 感知的負載平衡**：權衡前綴重用與請求成本，動態選擇最佳 P/D 分配策略。
- **工作整合優化**：本地 tokenization 減少前端處理時間 46.8%~49%。
- **多平台效能驗證**：在 NVIDIA H20-3e 與 Ascend 910C 平台上，vLLM-Router 吞吐量比基準版提升 5.51%~25.47%。
- **Prefix Caching 優化**：H20-3e C128 時前綴命中率達 95%，C64 時比基準版提升 5.51%。

## 結論
vLLM-Router 透過代理感知的調度機制與前綴緩存優化，在多種硬體平台上實現顯著效能提升，特別是在 TTFT 與 E2E 延遲方面表現突出，為大模型推理服務提供了更高效的解決方案。
---
