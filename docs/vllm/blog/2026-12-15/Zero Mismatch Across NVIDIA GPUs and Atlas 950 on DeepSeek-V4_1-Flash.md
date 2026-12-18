# Zero Mismatch Across NVIDIA GPUs and Atlas 950 on DeepSeek-V4.1-Flash

- **來源**: vLLM
- **發布日期**: 2026-12-15
- **原文連結**: https://vllm.ai/blog/2026-12-15-zero-mismatch-gpu-atlas950-deepseek-v41

## 核心主題
DeepSeek-V4.1-Flash 模型成功在 4× NVIDIA GPU 與 8× AMD Atlas 950 NPU 之間實現完全零誤差的 RL 訓練，驗證了跨供應商硬體的一致性。

## 關鍵重點
- **跨供應商一致性**：消除 NVIDIA CUDA/PTX 與 AMD CANN/BiSheng 架構間的數值漂移，所有 20/20 標準操作 SHA-256 摘要匹配
- **量化方案突破**：使用 Ozaki-packed int8 切片，FP4/FP8 操作符，確保批次不變性與精確 INT8×INT8→INT32 乘法
- **驗證結果**：所有 40/40 層隱藏狀態 16 字元前綴匹配，3,466/3,466 token 完全一致 (clip_frac = 0.0)
- **訓練架構**：單次前向 + 單 NPU 反向傳播，記憶體效率優化，40 層 transformer 全層 LoRA 訓練

## 結論
實驗成功證明跨供應商字面一致性，但生產部署仍需解決反向傳播、NPU 核融合及完整框架整合等限制。完整代碼與驗證證明可於 vllm-project/zero-mismatch-rl#15 獲取。

---