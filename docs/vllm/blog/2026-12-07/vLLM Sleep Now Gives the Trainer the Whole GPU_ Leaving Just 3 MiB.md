# vLLM Sleep Now Gives the Trainer the Whole GPU, Leaving Just 3 MiB

- **來源**: vllm.ai
- **發布日期**: 2026-12-07
- **原文連結**: https://vllm.ai/blog/2026-12-07-sleep-whole-gpu

## 核心主題
vLLM 睡眠技術透過四步優化，讓訓練器在 vLLM 休眠時能完整使用 GPU，將 GPU 記憶體從 16,730 MiB 降至僅 3 MiB，大幅提升 GPU 資源利用率。

## 關鍵重點
- **四步優化機制**：移除 CUDA context、CUDACheckpointExecutor 檢查點機制、Pinned staging + NUMA binding、跨節點支援（DP+EP、跨節點 IB/RoCE、MNNVL/NVLS）
- **記憶體優化效果**：DeepSeek-V4.1-Flash 模型在 GB300 節點上，睡眠 3-6 秒，醒來 4-7 秒，gsm8k 準確度變化在 ±0.01-0.02 範圍內，視為無影響
- **主要限制與解決方案**：驅動 580 支援檢查點，驅動 610 需使用 IMEX shim 繞過 MNNVL 限制；首次休眠因分配大量 host 記憶體，醒來時需重新載入，受 Swap 空間影響
- **環境變數設定**：建議禁用 Swap、使用 mlockall() 鎖定 worker 記憶體、設定 VLLM_WORKER_MULTIPROC_METHOD=強制綁定到單一 NUMA node

## 結論
vLLM 睡眠技術透過精確的記憶體管理和檢查點機制，成功將 GPU 剩餘記憶體從 128 MiB 降至 3 MiB，為 colocated RL 訓練提供了顯著的性能提升，同時保持了模型準確度穩定。

---
