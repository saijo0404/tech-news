# Welcome Qwen 4: Cutting-edge intelligence on-device

- **來源**: Hugging Face
- **發布日期**: 2026-12-04
- **原文連結**: https://huggingface.co/blog/qwen4

## 核心主題
Qwen4-35B-A3B 模型推出，具備多模態能力和 1M token 語境窗口的中型模型，支援本地部署。

## 關鍵重點
- **模型規格**：~35B 主要參數，~3.8B 活躍參數，~20.5B PLE 參數，1M token 語境窗，Apache-2.0 授權
- **架構特色**：多模態混合專家模型 (MoE)，256 位專家，支援原生文字、圖片、影片輸入，採用 Gated DeltaNet 與 Qwen 稀疏注意力 (QSA)
- **推理支援**：支援多 Token 預測 (MTP)，可調整推理努力程度 (xhigh/high/low/off)，提供 BF16、FP8、GGUF 等多種量化版本
- **生態系統支援**：日零支援 transformers、llama.cpp、vLLM、SGLang、MLX 等，支援工具調用與強化學習訓練
- **效能表現**：單請求生成速度約 330 tokens/秒 (vLLM)，效能超越同級模型，部分任務優於 Qwen 3.8 Flash Next
- **訓練與微調**：使用 TRL 的 GRPO 訓練器更新 LoRA 適配器，基於 CyberDefense Bench 驗證器結果選擇最佳檢查點
- **部署方案**：支援 AWS SageMaker AI、Google Cloud、Inference Endpoints、Dell Enterprise Hub 等多種平台
- **演示能力**：零射碼能力，可生成影片、簡報、網頁，支援自動工具選擇與推理解析
- **用戶反饋**：用戶對模型性能給予正面評價，部分用戶在舊硬體（如 RX580）上也能獲得良好性能

## 結論
Qwen4-35B-A3B 是 Qwen 團隊推出的高品質中型模型，具備多模態能力和本地部署支援，在各種任務中表現優異，並提供完善的生態系統和推理支援。
---
