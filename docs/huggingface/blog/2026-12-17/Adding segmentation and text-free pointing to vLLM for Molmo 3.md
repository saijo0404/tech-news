# Adding segmentation and text-free pointing to vLLM for Molmo 3

- **來源**: Hugging Face Blog
- **發布日期**: 2026-12-17
- **原文連結**: https://huggingface.co/blog/allenai/molmo3-vllm

## 核心主題
文章介紹了 Molmo 3 模型的點指與分割功能，以及如何在 vLLM 框架中實現這些功能。

## 關鍵重點
- Molmo 3 採用三級精細度點指機制（patch → subpatch → location），使用 grounding tokens 實現
- vLLM 需要大量架構修改來支援 Molmo 3 的複雜需求，包括 pre_process、embed_multimodal、embed_input_ids 等階段
- 解決方案是採用 vLLM-Omni 擴展，透過 request dictionary 追蹤 grounding state
- 功能限制：vLLM 的 FULL_AND_PIECEWISE 編譯模式、Prefix caching 等特性不支援
- 開發經驗：代碼代理有時會斷言問題不可能解決，但參考其他實現後可解決
- 基礎設施鎖定問題：建議研究社區不應過度著重短期可部署性

## 結論
文章提供了在 vLLM 中實現 Molmo 3 點指與分割功能的完整技術細節，同時提醒基礎設施開發者應保持 API 靈活性。

---