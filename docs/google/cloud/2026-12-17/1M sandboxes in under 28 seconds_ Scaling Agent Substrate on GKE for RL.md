# 1M sandboxes in under 28 seconds: Scaling Agent Substrate on GKE for RL

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-18
- **原文連結**: https://cloud.google.com/blog/topics/ai-infrastructure/scaling-agent-substrate-on-gke-1m-rl-sandboxes-in-28s/

## 核心主題
Google Cloud 推出 Agent Substrate，可在單一 GKE 集群中每秒啟動百萬級別隔離沙盒，解決代理強化學習（RL）訓練中的沙盒啟動延遲問題。

## 關鍵重點
- **極速啟動性能**：在單一 GKE 集群中，Agent Substrate 可在 28 秒內啟動 100 萬個並行沙盒，失敗率為零，比最近公開基準快 1.9 倍。
- **多太字节影像串流**：支援 55TB 獨特影像的即時串流，無需預載入，解決 RL 訓練中龐大模型影像的儲存與載入挑戰。
- **生產級穩定性**：在 628 台 VM 的標準 GKE 集群上，可持續維持超過 100 萬個活躍沙盒，並支援 5,000+ 次每秒的啟動/恢復頻率。
- **次秒級延遲**：P95 冷啟動時間低於 0.37 秒，P99 恢復時間低於 0.68 秒，確保訓練流程的即時性。
- **堅固隔離機制**：透過 gVisor 或微 VM 提供核心級隔離，防止沙盒間相互干擾，同時支援 6.57 百萬個任務的零失敗運行。

## 結論
Agent Substrate 成功在 GKE 上實現了百萬級沙盒的規模化與生產級可靠性，為 AI 代理強化學習訓練提供了可擴展、高性價比的基礎設施解決方案。

---