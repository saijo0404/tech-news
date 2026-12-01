# How agents are reshaping software engineering

- **來源**: Google Blog
- **發布日期**: 2026-11-30
- **原文連結**: https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/

## 核心主題
Google Antigravity 透過自主代理（agents）技術重塑軟體工程，整合 Gemini 4 系列模型（Neon、Hydrogen、Carbon）並推出 Orchestrator、/swarm 和 Remote Agents 等新功能，讓開發者能更高效地處理複雜的跨儲存庫程式碼任務。

## 關鍵重點
- **自主代理功能登場**：Google Antigravity 推出 Orchestrator、/swarm 和 Remote Agents，可協調多個 Gemini 4 模型在單一任務中協同處理規劃、執行與測試。
- **開發思維轉變**：從逐行編碼轉向任務層次思考，開發者可將複雜任務交予代理處理，並透過 Plugin Marketplace 存取超過 50 個開發工具與雲端服務。
- **動態模型調度**：Orchestrator 可根據任務需求動態切換模型（Carbon 負責架構規劃與驗證，Hydrogen 負責快速執行），在單一任務中實現近 Carbon 的成功率且快 19%、省 24% 資源。
- **平行代理協同**：/swarm 允許多個代理在隔離工作空間中平行運作，避免編輯衝突，並搭配驗證代理自動測試與審查差異。
- **程式碼庫設計重構**：為適應代理測試，需建立快速、確定性的測試套件與清晰儲存庫上下文，讓代理能自主驗證與修正程式碼。
- **生產環境驗證**：基於 Google 內部百萬級開發者實際使用經驗，/swarm 等工具經過複雜多包遷移與跨子系統故障排查驗證，具備實戰可靠性。
- **未來開發趨勢**：工具自動化處理重複性工作後，開發者可更專注於架構設計、產品判斷與解決複雜問題，縮短從創意到生產級軟體的距離。

## 結論
自主代理技術正在根本性改變軟體工程的工作方式，從單人逐行編碼轉向多模型協同、任務層次思考與自動化驗證。Google Antigravity 提供的平台與工具（Orchestrator、/swarm、Remote Agents）為開發者提供了處理複雜專案的新范式，而成功的關鍵在於建立可驗證的程式碼庫與適應代理能力的開發流程。

---