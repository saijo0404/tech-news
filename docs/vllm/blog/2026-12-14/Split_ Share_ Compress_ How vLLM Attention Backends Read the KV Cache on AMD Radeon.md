# vLLM Attention Backends on AMD Radeon GPUs

- **來源**: vllm.ai
- **發布日期**: 2026-12-14
- **原文連結**: https://vllm.ai/blog/2026-12-14-radeon-attention

## 核心主題
vLLM 在 AMD Radeon GPU 上通過 Split、Share 和 Compress 三大優化技術，顯著提升長上下文處理性能，其中 Split 優化貢獻了 97% 的解碼性能提升。

## 關鍵重點
- **Split (分割歷史)**：將請求歷史分割成多個工作組，讓 GPU 同時處理，R9700 GPU 每層時間從 4.37ms 降至 0.099ms，貢獻 97% 性能提升。
- **Share (共享 KV 載荷)**：將 KV 載荷共享到所有查詢頭，16 token 時提升 1.37-3.14 倍，8K 預填充塊提升 1.01-1.11 倍。
- **Compress (Octave 壓縮)**：使用 Octave 壓縮 KV Cache，可容納 1.86-3.59 倍更多 token，代價為 3/4-bit 損壓。
- **後端選擇建議**：R9700 和 RX 7900 XTX 使用 TRITON_ATTN，Strix Halo 改用 ROCM_RDNA_ATTN 或 ROCM_SEGMENTED_ATTN。
- **性能比較**：優化後端在 32K 提示下比 ROCM_ATTN 快 1.90-2.08 倍，可節省 97% 的 decode 時間。

## 結論
無單一後端在所有場景最佳，需根據提示長度、並發數和硬體測量選擇。Split 優化貢獻了 97% 的性能提升，剩餘 3-11% 來自注意力優化。共享 KV 載荷和壓縮 KV Cache 可進一步提升性能或節省記憶體。
---

檔案已成功儲存至指定路徑。