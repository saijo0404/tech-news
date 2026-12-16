# Introducing Diffusers_js_ local image_ video and music generation in your browser

- **來源**: Hugging Face
- **發布日期**: 2026-12-15
- **原文連結**: https://huggingface.co/blog/diffusersjs

## 核心主題
Hugging Face 推出 Diffusers.js，可在瀏覽器本地運行先進的擴散模型，支援圖片、影片、音樂生成，無需後端伺服器與 API key。

## 關鍵重點
- **八種模型類別**：支援圖片（Qwen-Image 2.1、FLUX.3 Klein、Ideogram 4.6、DreamLite 等）、影片（Wan 2.1）、音樂（ACE-Step 1.5）生成
- **本地化運行**：所有資料與生成內容皆在本地設備處理，無需伺服器與 API key
- **WebGPU 優化**：基於 @huggingface/kernels 優化 WebGPU 核心，支援 257 個 WebGPU 核心，部分模型比 PyTorch 快 1.14 倍
- **API 一致性**：支援 from_pretrained、LoRA、scheduler、CPU 離線等功能，可直接從 Hugging Face Hub 載入 GGUF、MLX、NF4 等格式
- **安裝方式**：可通過 npm 安裝或 CDN 引入，首次使用需下載模型權重（通常數 GB）
- **使用要求**：需要瀏覽器支援 WebGPU（推薦 Chrome 或 Edge），建議啟用 Chrome 實驗性 WebGPU 功能以提升效能

## 結論
Diffusers.js 讓使用者能在瀏覽器中直接運行大型 AI 模型，無需後端伺服器，是本地化 AI 生成工具的重要突破。代碼完全開源，鼓勵使用者提交功能請求並歡迎合作開發。
---