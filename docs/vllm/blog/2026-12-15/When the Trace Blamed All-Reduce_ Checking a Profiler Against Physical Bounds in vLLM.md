# When the Trace Blamed All-Reduce: Checking a Profiler Against Physical Bounds in vLLM

- **來源**: vLLM
- **發布日期**: 2026-12-15
- **原文連結**: https://vllm.ai/blog/2026-12-15-when-the-trace-blamed-all-reduce

## 核心主題
vLLM 團隊在 AMD MI355X 上進行性能優化時，發現 profiler 誤導性地將 all-reduce 標記為瓶頸，實際瓶頸位於 host 側的 HIP graph capture 不完整與 CPU contention。透過 roofline analysis 驗證後，真正瓶頸被定位為 W4A8 MoE GEMM 的記憶體綁定。

## 關鍵重點
- **診斷誤區**：profiler trace 顯示 all-reduce 佔用大量時間，但 roofline analysis 證明數據傳輸應僅需 0.16–0.26ms，實際 7.81ms 延遲主要來自 host 側等待
- **關鍵優化措施**：
  - 改用 AITER 核：rank stagger 減少 460 倍（7.81ms → 0.017ms）
  - 擴大 HIP graph capture：減少 eager fallback
  - 針對 TP 度數設定 MX-scale swizzling gate（TP1/TP2 用 swizzle，TP4/TP8 用 strided）
- **性能提升**：decode-heavy workload 提升 63%，prefill-heavy workload 提升 48%
- **TP8 vs TP4 差異**：TP8 在高併發（Concurrency 256）時吞吐量達 1.28x，但每 GPU 效能較 TP4 低 0.56x-0.64x
- **準確性維持**：GSM8K 測試準確度維持在 0.951-0.965 範圍，無顯著退步
- **瓶頸分析**：Decode 階段 W4A8 MoE GEMM 接近 bandwidth roof（3.8 FLOP/byte），Prefill 階段為 compute-bound（680 FLOP/byte，僅 24% compute roof）

## 結論
性能瓶頸不在所有歸約，而在 W4A8 分組 MoE GEMM 的記憶體綁定。解碼需要更少記憶體，預填充需要更好的磁磚和管道選擇。profiling trace 顯示時間分佈，但需透過 roofline analysis 才能識別真實瓶頸。

---