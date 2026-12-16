# Ash drives a real robot arm from an 8 GB Jetson, with skills learned in simulation

- **來源**: Hugging Face
- **發布日期**: 2026-12-15
- **原文連結**: https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm

## 核心主題
這篇文章展示了 Ash-Droid 模型如何在 8GB Jetson Orin Nano Super 邊緣設備上運行，並通過模擬訓練的技能控制真實機械臂完成複雜任務。

## 關鍵重點
- **模型輕量化**：Ash-Droid 只有 1.51B 參數，比原模型 π0.5 少 58%，成功在 8GB Jetson 上運行，決策時間僅 230ms
- **模擬訓練**：所有任務完全來自 MuJoCo 模擬器和腳本專家，沒有在真實機械臂上記錄任何演示數據
- **任務演示**：模型成功完成「拾起筆放入杯子」和「將零食棒遞給用戶」等任務，完全自主控制
- **性能優勢**：相比原模型 π0.5，Ash-Droid 決策速度快 1.7 倍，GPU 記憶體佔用少 2.3 倍

## 結論
這項成果證明了邊緣 AI 和模擬訓練的巨大潛力：通過物理引擎、腳本專家和視頻模型生成訓練數據，更多團隊可以將 capable 的機器人策略部署在自己的硬體上，無需依賴雲端服務。

---