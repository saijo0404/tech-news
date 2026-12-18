# Tokenizers v1.0.0 Release

- **來源**: Hugging Face Blog
- **發布日期**: 2026-12-16
- **原文連結**: https://huggingface.co/blog/tokenizers-v1-release

## 核心主題
Tokenizers v1.0.0 正式發布，帶來速度提升最多 50 倍、記憶體優化與跨平台支援，同時保證 99.99% 的相容性。

## 關鍵重點
- **速度大幅提升**：比上一版 0.23 快最多 50 倍，Llama 3 批次處理快 11 倍
- **記憶體優化顯著**：Llama 3 tokenizer 記憶體從 27.1 MiB 降至 9.8 MiB（2.7 倍減少），Python wheel 縮小 2.1 倍
- **99.99% 相容性保證**：token ids 與 0.23 版本在絕大多數情況下保持一致
- **跨平台支援**：支援 WebAssembly（瀏覽器端運行）、Python、Rust、JavaScript 等多種語言，16 個主要平台預編譯
- **零記憶體分配**：熱路徑上實現 0 次堆記憶體分配，64 線程池避免鎖競爭
- **多線程處理優化**：8 KiB 批次切分，大輸入優先處理

## 結論
Tokenizers v1.0.0 在性能、記憶體效率和相容性上都有顯著改進，特別適合大模型和批量處理場景。升級方式為 `pip install -U tokenizers`。

---

測試驗證涵蓋 50,000 個模型、4,047,185 個文件和 120,677 個對話，在 AMD EPYC 7R13 及 Apple M3 Ultra 平台上驗證通過。
