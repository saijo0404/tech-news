# Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning

- **來源**: Hugging Face Blog
- **發布日期**: 2026-12-02
- **原文連結**: https://huggingface.co/blog/allenai/molmoweb2

## 核心主題
MolmoWeb 2 是 AllenAI 推出的一系列開源視覺網頁代理模型，利用強化學習技術提升複雜網頁瀏覽任務的完成能力，並提供完整的開源訓練數據和代碼。

## 關鍵重點
- 提供三個大小的模型（4B、13B、27B），27B 模型在複雜任務上表現最佳，Odysseys 上完美完成率達 46.0%，超越 Claude Opus 4.6 的 44.5%
- 通過強化學習和安全性訓練，27B 模型在 WebTailBench-Refusals 上拒絕有害請求的能力從 61.9% 提升至 95.5%
- 使用異步強化學習架構，訓練效率提升三倍，並開發了單一 LLM 呼叫評估整個瀏覽嘗試的更高效方法
- 提供完整的開源生態系統，包括模型權重、訓練數據、訓練代碼和數據生成管道，讓開發者可以自訂和擴展
- 在 Online-Mind2Web 上，27B 模型任務成功率達 75.3%，4B 模型達 60.3%，在 WebVoyager 上 27B 模型得分 94.2%

## 結論
MolmoWeb 2 為開發者提供了開源視覺網頁代理的強大起點，通過開源訓練配方和強化學習，使研究者能夠理解並適應特定應用場景，同時顯著提升了任務完成能力和安全性。

---