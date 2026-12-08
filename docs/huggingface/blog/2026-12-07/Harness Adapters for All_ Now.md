# Harness Adapters for All

- **來源**: Hugging Face Blog
- **發布日期**: 2026-12-07
- **原文連結**: https://huggingface.co/blog/harness-adapters-for-all

## 核心主題
本文介紹了 Hugging Face 的 Harness Adapters 技術，透過訓練小型權重（LoRA）讓開源模型能更有效率地使用特定工具，同時提升準確性並減少 Token 消耗。

## 關鍵重點
- **技術原理**：在推理時載入適配器與基礎模型，可提升特定領域表現。例如 Inkling 2 Mini Pi 適配器在 Terminal-Bench 2.1 上解決率達 70.8%，高於基礎模型的 56.2%。
- **訓練方法**：使用 TRL 的 AsyncGRPOTrainer，記錄模型生成的 token 並驗證結果，獎勵成功且工具呼叫較少的嘗試。
- **訓練了 6 個適配器**：涵蓋 Pi、Hermes Agent、Codex CLI、Oh My Pi、OpenCode 及 DeepSeek Harness。
- **Token 效率優化**：適配器在 Token 效率與工具呼叫次數上平均減少 38-40%，在高推理努力（xhigh）下訓練的 adapter 可減少 35–59% 輸出 token。
- **訓練注意事項**：監控 harness 執行健康狀況、確保每步足夠的任務群組數（建議梯度累積步數 GA 16）、控制截斷率，增加 token 預算以容納更長推理。
- **零優勢組管理**：GRPO 訓練中過濾掉模型總是成功或失敗的任務，零優勢組比例從 53.4% 降至 23.2%。
- **環境問題排查**：常見問題包括驗證器超時、Shell 環境不匹配、grader 崩潰及 sandbox 限制，透過檢查原始軌跡可發現這些問題。
- **安全代理（safeagents）**：用於防止獎勵黑客行為，可識別並阻止潛在的攻擊嘗試，但需定期審查規則以避免誤殺合法行為。
- **訓練策略**：建議合併不同語言與CVE修復的adapter，而非單一檢查點。
- **發布規範**：模型卡片需標記 harness-adapter 標籤，以便社區發現與測試。

## 結論
Harness Adapters 技術透過訓練小型權重模型，能顯著提升開源模型在特定任務上的表現，同時大幅減少 Token 使用量，是提升模型效率與準確性的有效方法。

---
