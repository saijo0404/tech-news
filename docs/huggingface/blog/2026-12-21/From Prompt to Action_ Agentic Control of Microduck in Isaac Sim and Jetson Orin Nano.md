# From Prompt to Action: Agentic Control of Microduck in Isaac Sim and Jetson Orin Nano

- **來源**: Hugging Face
- **發布日期**: 2026-12-21
- **原文連結**: https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck

## 核心主題
NVIDIA Isaac Sim 現在支援 Microduck 的原生 API，開發者可以在模擬環境中建立和測試機器人應用程式，並使用 Hermes 代理（基於 NVIDIA Cosmos 和 Nemotron 3.5 Bolt）在 Jetson Orin Nano 上實現場景理解、導航和場景問答。

## 關鍵重點
- **硬體在迴路（HIL）設定**：使用 NVIDIA Isaac Sim 6.2 在 GPU 工作站上模擬 Microduck，Jetson Orin Nano 運行代理應用程式和 Pollen 機器人控制器，實現模擬與實體的一致性。
- **AI 模型整合**：NVIDIA Nemotron 3.5 Bolt E2B 2GB 用於語言理解和工具選擇，NVIDIA Cosmos 3 Edge 作為視覺語言模型（VLM）分析 Microduck 相機的影片，兩者均在 Jetson 上本地運行。
- **功能測試驗證**：成功測試了「坐下來」、「站起來」、「環顧四周並描述所見」、「走向藍色球」和「滾翻」等指令，驗證了代理對 Microduck 的控制能力。
- **統一應用程式介面**：同一套應用程式介面可同時控制實體 Microduck 和模擬版本，開發者可在 Isaac Sim 中重複測試各種場景。

## 結論
這項技術使開發者能夠在模擬環境中測試機器人應用程式，並使用相同的應用程式介面控制實體或模擬的 Microduck，大幅降低了實物部署的風險與成本。

---