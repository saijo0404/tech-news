# Cut Diffusion Model Latency on RTX GPUs with Torch-TensorRT-RTX

- **來源**: NVIDIA Technical Blog
- **發布日期**: 2026-12-17
- **原文連結**: https://developer.nvidia.com/blog/cut-diffusion-model-latency-on-rtx-gpus-with-torch-tensorrt-rtx/

## 核心主題
這篇文章介紹如何使用 NVIDIA TensorRT RTX 結合 torch.export 和 Torch-TensorRT-RTX 編譯，來大幅加速 FP8 分佈式模型推理，在 RTX GPU 上可達 3.30x 速度提升。

## 關鍵重點
- 使用 torch.export 導出分佈式模型，再用 Torch-TensorRT-RTX 提前編譯成 TensorRT RTX 引擎，最後將引擎重新置入 Hugging Face Diffusers 流程中
- 在 FLUX.2 Klein 4B 和 FLUX 3 Image Klein 模型測試中，比 PyTorch eager 快 3.30x，峰值 GPU 記憶體減少約 25%
- 完整可運行工作流已發布為 Jupyter Notebook，位於 TensorRT RTX 演示存儲庫中，PyTorch 開發者無需學習 ONNX 或新運行時 API 即可使用
- 支援 NVIDIA Blackwell 或 Ada Lovelace 架構的 RTX GPU，但 NVFP4 不支援 Ada Lovelace 架構

## 結論
對於需要加速分佈式模型推理的 PyTorch 開發者，這是一個簡單實用的教程，只需四步即可完成從模型導出到推理加速的完整流程。

---