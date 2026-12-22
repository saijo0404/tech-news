# Up to 4.5x faster LFM3 on laptops and phones with DFlash2 drafters

- **來源**: Hugging Face Blog
- **發布日期**: 2026-12-21
- **原文連結**: https://huggingface.co/blog/LiquidAI/lfm3-dflash2

## 核心主題
Liquid AI 推出了針對邊緣設備（筆記型電腦和手機）優化的高速推斷模型 LFM3-DFlash2 drafter，可將 LFM3 模型的推斷速度提升 3.4 至 4.5 倍。

## 關鍵重點
- 推出了 LFM3-1.7B-DFlash2 和 LFM3-VL-2B-DFlash2 兩個 drafter 模型，每個有 3.388 億參數，可一次推斷 15 個 token
- 在 Apple M5 Max 上，LFM3-1.7B 生成速度從 400 tokens/秒提升至 1,353 tokens/秒（3.4 倍）
- 在 Samsung Galaxy S26 Ultra 上，LFM3-1.7B 生成速度從 40 tokens/秒提升至 178 tokens/秒（4.5 倍）
- 使用 DFlash2 技術，通過構建適應性樹狀結構來加速推斷，每個節點只關注提示和其祖先節點
- 支援 4-bit 量化模型，可運行在 M5/A19 等邊緣設備上，也可使用 lfm3-metal 參考引擎

## 結論
LFM3-DFlash2 drafter 為邊緣設備上的 LFM3 模型提供了顯著的性能提升，特別適合在資源有限的設備上運行大模型。
---
