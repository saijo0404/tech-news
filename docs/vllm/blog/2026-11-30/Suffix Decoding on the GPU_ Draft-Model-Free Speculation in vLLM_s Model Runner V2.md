# Suffix Decoding on the GPU: Draft-Model-Free Speculation in vLLM's Model Runner V2

- **來源**: vLLM Blog
- **發布日期**: 2026-11-30
- **原文連結**: https://vllm.ai/blog/2026-11-30-suffix-decoding-mrv2

## 核心主題
vLLM v0.34.0 推出了全新的 GPU 原生後綴解碼實現，無需 draft 模型即可提升推理速度，並支援異步調度。

## 關鍵重點
- **無需 draft 模型**：利用請求歷史和已完成回應的語料庫進行推測，比傳統方法更輕量
- **GPU 原生設計**：完全在 GPU 上運行，支援異步調度，不再依賴 Arctic Inference CPU 套件
- **性能大幅提升**：比上一代 Arctic Inference 實現快 1.05-1.22 倍，在高併發場景下仍保持優勢
- **適應性驗證**：根據負載動態調整驗證槽位數量，在低併發時驗證更多，高併發時優化驗證成本

## 結論
新實現通過 GPU 原生後綴解碼技術，在各種工作負載下都表現優於上一代方案，特別是在高併發場景和 RL 模擬等重複性輸出場景中，性能提升最為顯著。

---