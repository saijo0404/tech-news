# Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments

- **來源**: Hugging Face
- **發布日期**: 2026-12-01
- **原文連結**: https://huggingface.co/blog/allenai/dr-tulu2

## 核心主題
Hugging Face 推出了 DR Tulu 2，一個基於 4B 參數的開源深度研究代理，並開發了 DR-Anything 框架來自動構建模擬訓練環境，在 10 個挑戰性基準測試中達到 9 個的 SOTA。

## 關鍵重點
- DR-Tulu2-4B 在 10 個挑戰性基準測試中達到 9 個的 SOTA，優於 Tongyi DeepResearch（帶有頁面摘要器）和 Nemotron 3 Super 120B-A12B
- DR-Anything 框架允許自動生成多樣化的搜索任務和模擬搜索環境，無需使用昂貴的商業搜索 API，大幅降低訓練成本（從 $4,548 降至 $17.52）
- 在模擬環境中訓練的代理在真實網頁搜索上表現與使用真實網頁訓練的代理相當，沒有模擬到現實的差距（sim-to-real gap）
- DR-Tulu2-4B 使用 128,000-token 上下文窗口和最多 150 個工具調用，優化了研究技能，並通過在 General Web、Science 和 Finance 三個環境中訓練來提升表現

## 結論
DR Tulu 2 和 DR-Anything 框架的推出為開源深度研究代理提供了新的訓練方法，通過模擬環境大幅降低訓練成本並提高可擴展性，同時確保訓練效果能轉移至真實世界應用。

---

檔案已成功儲存至指定路徑。