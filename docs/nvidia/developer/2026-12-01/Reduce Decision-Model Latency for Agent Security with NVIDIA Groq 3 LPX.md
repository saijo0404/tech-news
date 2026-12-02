# Reduce Decision-Model Latency for Agent Security with NVIDIA Groq 3 LPX

- **來源**: NVIDIA Developer Blog
- **發布日期**: 2026-12-01
- **原文連結**: https://developer.nvidia.com/blog/reduce-decision-model-latency-for-agent-security-with-nvidia-groq-3-lpx/

## 核心主題
NVIDIA Groq 3 LPX 硬體加速決策模型，提升代理安全檢查（agent watchdog）效能。

## 關鍵重點
- 決策模型（如 Jev、Clef）能產生單一決策而非 token 序列，適合安全閘控
- Groq 3 LPX 採用編譯器排程、確定式執行，每 rack 256 LPUs，P95 延遲在中位數延遲 2% 以內
- Benchmarks 顯示 LPX 對 Gemma 4 31B 決策延遲降低 11 倍（中位數）和 26 倍（P95），對 ModernBERT 降低 17 倍，對 Clef 27B 降低 30 倍

## 結論
Groq 3 LPX 使代理安全檢查能更快、更智能地運作，同時保持代理工作流的響應性。
---