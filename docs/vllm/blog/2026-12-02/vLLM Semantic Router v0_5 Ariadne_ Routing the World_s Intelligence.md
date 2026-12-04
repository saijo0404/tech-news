# vLLM Semantic Router v0.5 Ariadne: Routing the World's Intelligence

- **來源**: vLLM
- **發布日期**: 2026-12-02
- **原文連結**: https://vllm.ai/blog/2026-12-02-v0.5-vllm-sr-ariadne-release

## 核心主題
vLLM Semantic Router v0.5 Ariadne 是一個重大更新，將路由決策整合到單一模型中，並提供完整的路由記錄追蹤，從單一提示到編碼代理的第一百次工具調用。

## 關鍵重點
- **單一決策模型**：使用單一模型來處理所有路由決策，包括分類、評分和判斷，無需訓練分類器或收集示例庫
- **單一閘道**：vllm-sr connect 命令可以將 Claude Code、Codex 等編碼代理連接到路由系統，支持代理間任務交接
- **更小的堆疊**：Router 現在包含 API 服務器和內置模型運行時，減少了一個容器，使用 vllm-srun 替代多個運行時
- **插件只執行動作**：15 種插件類型減少到 11 種，並新增了 masking 功能，在供應商讀取前將個人數據替換為佔位符
- **可解釋的成本**：每個記錄都包含成本、基準和節省，支出預算按運行和用戶應用
- **每個路由都有證據**：保留路由記錄，Shadow Dispatch 嘗試其他候選者，recipe-lab 在推廣前測量配方變更
- **以運行為中心的儀表板**：重新設計的儀表板，包含側邊欄、⌘K 命令菜單和請求時間線，新增隱私和 API 功能

## 結論
這是一個重大更新（breaking release），需要運行 vllm-sr config migrate 進行配置遷移。Ariadne 通過單一決策模型和完整的路由記錄追蹤，使路由更便宜、更可解釋，並為 Semantic Router Labs 奠定了基礎。

---