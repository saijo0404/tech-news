# Can Your Agent's Memory Find the Answer? Introducing recall-eval

- **來源**: Hugging Face Blog
- **發布日期**: 2026-12-09
- **原文連結**: https://huggingface.co/blog/recall-eval

## 核心主題
Hugging Face 推出了 recall-eval 數據集，用於評估記憶工具在真實程式碼代理（coding agent）日誌中尋找答案的能力，並提供完整的評估框架。

## 關鍵重點
- **數據集結構**：包含 676 個問題，涵蓋六個集合（英語、中文、葡萄牙語），來自真實的程式碼代理日誌和對話記錄
- **評估方法**：提供零依賴評分器（score.py）和基礎記憶工具（baseline.py），可讓開發者自行測試記憶工具表現
- **funes 表現**：funes 1.14.0 在四個程式碼代理集合上達到 71%-86% 的 found@8，優於單訊息基準線
- **關鍵技術**：混合搜索（semantic + BM25）、交換框架（exchange framing）和本地交叉編碼器重排序（gte-reranker-modernbert-base）

## 結論
recall-eval 為開發者提供了完整的記憶工具評估框架，funes 作為開源解決方案在該基準上表現優異，特別適合需要本地化、無 API 鍵的程式碼代理記憶管理。
---
