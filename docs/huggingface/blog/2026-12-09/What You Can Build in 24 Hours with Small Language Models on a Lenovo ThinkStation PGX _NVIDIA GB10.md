# What You Can Build in 24 Hours with Small Language Models on a Lenovo ThinkStation PGX

- **來源**: Hugging Face Blog
- **發布日期**: 2026-12-09
- **原文連結**: https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx

## 核心主題
Dharma-AI 在 Lenovo/NVIDIA Hackathon 上，使用 Lenovo ThinkStation PGX（搭載 NVIDIA GB10 晶片，128GB 統一記憶體）在 24 小時內成功訓練、量化並部署多個小型 AI 模型，解決受監管行業公司使用 AI 助手時敏感資訊外洩的問題。

## 關鍵重點
- **24 小時成果**：完成 2 個模型訓練、2 個模型量化、4 個模型推理服務，並實現 overnight 持續學習 4 次
- **三級保密性分類**：每頁文件分類為「不敏感」、「可匿名化」、「不可匿名化」，確保敏感資訊保護
- **決策模型**：d1-600M 微調，返回機率而非文字，決策成本約 60ms，快速且高效
- **DharmaOCR V2**：針對巴西文檔優化，vocab 從 248,320 降至 83,831 tokens，大幅提升效率
- **匿名化器**：Qwen3.5-2B 訓練，包含 19 個標籤，符合 LGPD 法規要求
- **關鍵數據**：實體層召回率 96.2%，文件洩漏率 15%（特別是憑證類），持續學習後準確率從 98.5% 降至 87.6%
- **成本優化策略**：簡單任務使用 Nemotron（PGX 本地）、中等任務使用 Claude Sonnet、複雜任務使用 Claude Opus
- **挑戰與改進**：憑證類（API keys、AWS keys）識別率最低，15% 文件存在洩漏風險，需持續改進模型準確性

## 結論
單一桌面機器在 24 小時內成功運行三個模型並持續學習，證明小型專業模型在企業環境中的可行性。專業基礎設施（如 NVIDIA B200/B300）可擴展至更大規模。此方案為受監管行業提供了成本效益高且可部署的 AI 安全解決方案。
---