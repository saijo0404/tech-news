# Phonon gets smaller: open-sourcing three Text-to-Speech models from 12 MB to 22 MB

- **來源**: Hugging Face Blog
- **發布日期**: 2026-12-15
- **原文連結**: https://huggingface.co/blog/phonon-small

## 核心主題
Gradium 推出三款更輕量的開源文本轉語音模型，將模型大小從 12 MB 降至 22 MB，同時保持高品質。

## 關鍵重點
- 推出三款新模型：Phonon 4.5M（9 個內建語音）、Phonon 6.8M（支援自訂語音克隆）和 Phonon 13M（支援自訂語音克隆）
- 模型大小從 12 MB 降至 22 MB，比之前的 31M 模型小超過 5 倍
- 在盲聽測試中，Phonon 13M 在 152 次對決中贏得 89 次，表現優於 31M 模型
- 語音識別準確度提升：在數字、日期、貨幣等困難句子上，Phonon 13M 的詞誤率為 1.83%，低於 31M 模型的 2.08%
- 編碼器參數從 10.3M 降至 2.7M，接近 4 倍壓縮
- 支援在微控制器、瀏覽器、手機等小型設備上運行
- 可在 Gradium Studio 中設計或克隆自訂語音

## 結論
這些小型模型在保持高品質的同時，大幅降低了部署門檻，使文本轉語音技術更容易應用於嵌入式設備和消費性電子產品。
---
