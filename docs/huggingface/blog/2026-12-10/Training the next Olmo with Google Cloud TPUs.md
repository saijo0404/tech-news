# Training the next Olmo with Google Cloud TPUs

- **來源**: Hugging Face
- **發布日期**: 2026-12-10
- **原文連結**: https://huggingface.co/blog/allenai/google-cloud-neurips

## 核心主題
Ai2 與 Google Cloud 合作，使用 Google Cloud TPU 訓練下一個 Olmo 模型，展現開放式訓練配方在不同硬體上的可移植性。

## 關鍵重點
- 下一個 Olmo 模型擁有 726 億參數，僅 41 億參數在每個 token 時活躍，使用 3072 片 Cloud TPU v4 晶片在 17.8 天內訓練 14 兆 token。
- 初步評估顯示該模型表現與 Olmo 3 32B 相當或更好，但訓練計算量減少約 70%。
- 訓練配方在 PyTorch 和 MaxText 兩個框架間保持一致，並驗證了跨框架的可移植性。
- 模型採用混合專家架構，結合 Olmo Hybrid 和 EMO 技術，並優化專家路由策略。
- 後續訓練（中訓練和監督微調）也在 MaxText 上進行，強化學習已開始。

## 結論
這次合作展示了開放式訓練配方可以成功移植到不同的硬體和軟體堆疊，並為高效模型設計和訓練開拓了新方向。預計 2027 年初發布。
---