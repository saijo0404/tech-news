# QVAC TranscribePsy2: More Accurate Multilingual Speech Recognition, from Phone to GPU

- **來源**: Hugging Face
- **發布日期**: 2026-12-10
- **原文連結**: https://huggingface.co/blog/qvac/transcribepsy2

## 核心主題
Tether AI Research 推出了第二代開放式語音識別模型 TranscribePsy2，提供兩個版本（0.6B 和 250M-EU-sub），支援多語言語音識別，可在手機、筆記本電腦和 GPU 上運行。

## 關鍵重點
- TranscribePsy2-0.6B 支援 25 種歐洲語言，在所有測試集上比 NVIDIA Parakeet-TDT-0.6B-v3 更準確，英文少 19% 錯誤，多語言少 17% 錯誤
- TranscribePsy2-250M-EU-sub 支援 8 種語言，在相同大小下比第一代少 27% 英文錯誤和 25% 多語言錯誤
- 模型可在手機和筆記本上以 GGUF 格式運行，在 GPU 上通過 NeMo 或 TensorRT 運行，fast-gpu-asr 可達 17,000 倍實時速度
- 模型以 Apache 2.0 許可證開源，供研究和教育用途

## 結論
這是一個重要的開放式多語言語音識別模型，為研究和教育提供了更準確、更高效的解決方案，可從手機端設備運行到 GPU 加速推理。
---
