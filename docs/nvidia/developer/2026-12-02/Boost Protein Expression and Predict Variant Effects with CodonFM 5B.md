# Boost Protein Expression and Predict Variant Effects with CodonFM 5B

- **來源**: NVIDIA Technical Blog
- **發布日期**: 2026-12-02
- **原文連結**: https://developer.nvidia.com/blog/boost-protein-expression-and-predict-variant-effects-with-codonfm-5b/

## 核心主題
CodonFM 推出了兩個新的 50 億參數模型，用於變異效應預測和密碼子優化，以協助治療性 RNA 設計。

## 關鍵重點
- **同義序列變異處理**：CodonFM-5B 和 CodonFM-5B-CDWT 模型使用單個密碼子而非氨基酸進行分詞，保留氨基酸模型無法區分的同義序列變異。
- **蛋白質表達優化**：使用 CodonFM 指導的設計使 GFP 和 luciferase 的蛋白質表達分別提高近 4 倍和 2 倍，在 A549 人類上皮細胞中驗證有效。
- **致病性變異識別**：在 ClinVar 數據集上，5B 模型優於其他方法，能更好地區分致病性同義變異與良性變異。
- **癌症變異評估**：在 1,471 個癌症觀察到的同義變異上，5B 模型表現優於其他演算法，特別適用於腫瘤抑制基因和癌基因評估。
- **mRNA 設計應用**：EnCodon 5B 在 mRNA 設計任務中表現優於其他模型，包括兩個最優方法，可支援序列嵌入提取。

## 結論
CodonFM 5B 模型為 RNA 序列設計和變異解釋提供了強大的工具，特別適合治療性 RNA 設計和疫苗開發。研究人員可透過 NVIDIA-BioNeMo/CodonFM GitHub 儲存庫獲取完整程式碼，並從 Hugging Face 下載 EnCodon-5B 和 EnCodon-5B-CDWT 檢查點。

---