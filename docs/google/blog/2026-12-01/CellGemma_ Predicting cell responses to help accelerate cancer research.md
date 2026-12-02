# CellGemma: Predicting cell responses to help accelerate cancer research

- **來源**: Google DeepMind
- **發布日期**: 2026-12-01
- **原文連結**: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/

## 核心主題
Google DeepMind 推出了 CellGemma，一個開源基礎模型，用於預測人類細胞對治療方案的反應，並與學術合作夥伴合作驗證了其預測能力。

## 關鍵重點
- CellGemma 基於 Gemma 4 E4B 架構，可運行於單一現代工作站 GPU，無需昂貴的雲端計算集群，使生物科學家能低成本進行大規模虛擬篩選
- 模型在超過 5.64 億個細胞狀態上訓練，能預測四類生物干預措施（化學藥物、免疫信號蛋白、CRISPR 基因干擾、真實治療）的細胞反應
- 與學術合作夥伴合作，成功識別出能增強先前對 CAR T 免疫療法產生抗性的腫瘤細胞的候選藥物，並在實驗室驗證成功
- 模型在 32 個基準評估中是唯一超越人口平均值的模型，準確預測基因活性變化，且比簡單統計平均多捕捉近 50% 的生物信號

## 結論
CellGemma 以 Apache 2.0 開源許可發布，使科學界能直接在本地運行虛擬篩選，加速癌症治療研究並識別新的治療途徑，特別有助於克服藥物抗性和探索已知化合物在新細胞情境中的應用。
---
