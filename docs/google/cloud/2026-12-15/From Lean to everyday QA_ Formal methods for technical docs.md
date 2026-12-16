# From Lean to everyday QA: Formal methods for technical docs

- **來源**: Google Cloud Blog Developers & Practitioners
- **發布日期**: 2026-12-16
- **原文連結**: https://cloud.google.com/blog/topics/developers-practitioners/from-lean-to-everyday-qa-formal-methods-for-technical-docs/

## 核心主題
本文介紹如何將形式化方法（Formal Methods）應用於技術文檔的自動化檢查，結合 Gemini LLM 與 Z3 約束求解器來發現文檔中的細微錯誤。

## 關鍵重點
- 使用 Z3 約束求解器與 Gemini LLM 組建混合管道，可自動檢查文檔中的數學錯誤、邏輯矛盾和規格不一致
- 形式化方法（如 Z3）比傳統證明助手更適合日常文檔檢查，因為它能快速驗證約束並提供具體反例
- 系統可檢測多種錯誤類型：數值範圍錯誤（如 10TB vs 10TiB）、防火牆規則漏洞、權限最小化建議等
- 混合管道工作流程：解析器提取結構化數據 → Gemini 提取文檔主張 → Z3 驗證約束 → 返回反例給 Gemini 修復

## 結論
通過形式化方法與 LLM 的結合，可以大幅降低技術文檔的錯誤率，確保文檔與後端規格的一致性。
---
