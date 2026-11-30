# Taking Trainium3 to the Track: Generating Videos with LTX-2.5

- **來源**: Hugging Face Blog
- **發布日期**: 2026-11-27
- **原文連結**: https://huggingface.co/blog/video-trainium3

## 核心主題
作者利用 AWS Trainium3 機器（trn3.48xlarge，64 NeuronCores）成功運行 LTX-2.5 模型，將影片生成性能提升至與 LTX API 相當的水平，並分享了詳細的優化過程。

## 關鍵重點
- **性能突破**：優化後，10 秒 2048×1024 影片只需 22-23 秒，比 LTX API（23.7 秒）更快，且僅使用一半的機器資源。
- **技術挑戰**：原始模型無法直接在 Trainium3 上運行，需透過張量並行（Tensor Parallelism）和序列並行（Sequence Parallelism）進行拆分。
- **優化策略**：包括將 GELU 計算改為 fp32、優化記憶體分配、將影片解碼移至 NeuronCores 等，使端到端時間從 280 秒降至 8 秒（提升 35 倍）。
- **影片生成方式**：使用 JSON 格式的鏡頭清單（film），每個鏡頭之間透過 from/to 鍵值鏈接，確保角色和場景一致性。
- **實際成果**：成功生成 seal、fox 和 goat 三部短片，可重複使用相同代碼和鏡頭文件獲得一致結果。

## 結論
這篇文章展示了在 AWS Trainium3 上運行 LTX-2.5 模型的完整優化過程，證明了該硬體在影片生成領域的潛力。對於希望利用 AWS 硬體進行 AI 創作的開發者，提供了寶貴的技術參考和性能基準。
---