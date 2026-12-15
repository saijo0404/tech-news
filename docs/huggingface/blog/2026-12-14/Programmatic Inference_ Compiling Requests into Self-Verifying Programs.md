# Programmatic Inference: Compiling Requests into Self-Verifying Programs

- **來源**: Hugging Face Blog
- **發布日期**: 2026-12-14
- **原文連結**: https://huggingface.co/blog/ibm-research/programmatic-inference

## 核心主題
IBM Research 推出的 Programmatic Inference (ProgInf) 技術，透過將用戶請求編譯成可自我驗證的程式來解決大模型推理中的驗證問題，顯著提升指令遵循能力。

## 關鍵重點
- **技術架構**：Program Generator 生成特定請求的 Python 程式，Executor 執行程式並調用模型，使用 Granite 4.1 模型（3B 與 8B 版本）進行示範
- **三大優勢**：推理時檢查需求（生成輸出前即可驗證）、失敗自動修復（檢查失敗時自動重試）、可檢查的答案（提供程式碼與執行軌跡）
- **性能提升**：3B 模型在指令遵循任務上平均提升 4.7 分，8B 模型平均提升 5.3 分；3B 版本在指令遵循任務上可達 8B 直接推理的表現
- **訓練方法**：使用 GRPO (Group Relative Policy Optimization) 進行訓練，3B 模型使用 34,000 對指令-程式數據，8B 模型使用 24,000 對數據
- **修復策略比較**：本地修復（3B 增益 +2.3，8B 增益 +1.7，額外 token ~175）、拒絕採樣（3B 增益 +2.2，8B 增益 +2.2，額外 token ~322）、Best-of-N（3B 增益 +2.7，8B 增益 +2.1，額外 token ~495）、重跑整個程式（3B 增益 +0.9，8B 增益 +0.6，額外 token ~121）
- **應用範例**：以「列出月白天可見的三個原因」為例，系統自動生成包含欄位檢查、行數驗證與字數限制的表格程式，並自動重試直到通過所有檢查

## 結論
Programmatic Inference 技術透過程式化推理顯著提升了大模型的指令遵循能力，特別適用於多項限制條件的企業需求。訓練後的程式可執行性大幅提升，替代方法（答案僅微調、代理分拆）無法複製相同效果。
---