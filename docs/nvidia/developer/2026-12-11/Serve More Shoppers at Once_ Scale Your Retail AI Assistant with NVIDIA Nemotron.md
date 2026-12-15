# Serve More Shoppers at Once: Scale Your Retail AI Assistant with NVIDIA Nemotron

- **來源**: NVIDIA Developer Blog
- **發布日期**: 2026-12-11
- **原文連結**: https://developer.nvidia.com/blog/serve-more-shoppers-at-once-scale-your-retail-ai-assistant-with-nvidia-nemotron/

## 核心主題
這篇文章介紹了 NVIDIA 的零售購物助手 AI 藍圖，使用 Nemotron 3.5 Super VL 模型，並通過前綴緩存優化來提升服務效率。

## 關鍵重點
- NVIDIA AI Blueprint 提供開放參考代理，基於 LangChain Deep Agents 和 Nemotron 3.5 Super VL，幫助零售商衡量和優化推理成本
- 使用 OpenTelemetry 追蹤每個模型調用，在 Arize Phoenix 中記錄真實購物流量
- 在四張 H100 GPU 上測試顯示，啟用前綴緩存可使吞吐量提升 1.4 至 1.7 倍，TTFT 減少一半
- 約 60% 的提示 token 來自緩存，減少 2.5 倍的預填充計算
- 四 GPU 服務器在啟用緩存時可處理每秒 5.4 個請求
- NVIDIA Dynamo KV 感知路由可服務 8 倍更多用戶並減少 85% 的首 token 延遲

## 結論
通過優化推理成本，零售商可以更經濟地服務更多消費者，同時保持 AI 助手的專業性和準確性。

---