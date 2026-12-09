# SPECTER3: Embeddings for scientific search and patent retrieval

- **來源**: Hugging Face
- **發布日期**: 2026-12-08
- **原文連結**: https://huggingface.co/blog/allenai/specter3

## 核心主題
Hugging Face 推出 SPECTER3 系列嵌入模型，專為科學文獻和專利檢索優化，並同步發布 SPECTER-Bench 評估集，顯著提升科學搜索的準確性和效率。

## 關鍵重點
- **模型升級**：相比 SPECTER2，SPECTER3 支持整篇文檔（最多 32,000 tokens），並引入任務指令而非適配器，更貼合科學搜索實際需求。
- **四種模型規模**：提供從 2.7 億到 40 億參數的四個模型版本（SPECTER3-small/base/large/late），平衡計算成本與檢索能力。
- **專利檢索支持**：首次將專利文檔納入訓練數據，擴展應用場景至專利優先技術查證。
- **性能提升**：SPECTER3-base 在 54 個測試集上平均 nDCG@10 達 0.828，超越 SPECTER2（0.721）和同規模通用模型。
- **壓縮優化**：支持 Matryoshka 學習和二進位量化，可在降低儲存需求時保持檢索品質。
- **SPECTER-Bench 評估集**：包含 11 個訓練任務、28 個開發集、54 個測試集，並透過 LLM 過濾假陰性，提升評估品質。

## 結論
SPECTER3 系列模型與 SPECTER-Bench 評估集為研究者與開發者提供了更強大的科學文獻檢索工具，特別適合需要處理長文檔、專利檢索及高品質評估的場景。

---