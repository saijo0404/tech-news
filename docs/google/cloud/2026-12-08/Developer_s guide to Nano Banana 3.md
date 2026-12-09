# Developer's Guide to Nano Banana 3

- **來源**: Google Cloud Blog
- **發布日期**: 2026-12-08
- **原文連結**: https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3/

## 核心主題
Google 推出 Nano Banana 3，提供生產級 AI 圖像生成與編輯能力，支援高解析度輸出、透明背景生成及對話式迭代編輯。

## 關鍵重點
- **生產級控制**：支援解析度提升（原生 1K/2K，可上標至 2K/4K/8K）、佈局控制、定位、合成與後處理，並自動包含 SynthID 水印與 C2PA 內容憑證。
- **對話式編輯能力**：透過文字描述逐步 refine 圖像，支援遮罩式編輯（二進位遮罩）與多層分解（將扁平圖像分解為可編輯層疊 SVG）。
- **軟掩膜編輯**：支援透過草圖、塗鴉、箭頭或方框標記圖片特定區域，模型可自然融合周圍光影進行編輯。
- **層狀輸出**：自動將輸入圖片分解為背景層與多個透明前景物體層，並生成包含可編輯文字、命名層與嵌入圖層的自包含 SVG。
- **雲端儲存直接交付**：設定 delivery="uri" 可將渲染圖片直接寫入 Cloud Storage bucket，返回 URI 而非 Base64 字串。
- **API 整合**：支援 Interactions API 與現有 generateContent 整合，並提供工具使用（Web 搜索、圖片搜索）與參考媒體（視頻到圖片、多參考圖片）功能。

## 結論
Nano Banana 3 提供完整的開發者體驗，從概念生成到雲端交付，並透過 SDK 整合所有功能，使開發者能輕鬆構建生產級 AI 圖像工作流。
---
