# DeepSeek-V4.1-Flash-1214 · 本地部署成本、演进与 Coding 定位

在线体验（GitHub Pages）：**[https://shellus.github.io/deepseek-local-cost/](https://shellus.github.io/deepseek-local-cost/)**

一个零外部依赖、纯静态三页交互式看板，聚焦 **DeepSeek-V4.1-Flash-1214**（MIT 开源，552B MoE + 196B Engram 条件记忆，Prefill 8B / Decode 16B 激活，原生混合精度权重 ~510GB，1M 上下文 KV Cache < 1GB）的本地部署方案、成本测算与生态位定位。

## 三个页面视图（支持 URL `?page=` 直达）

1. **部署方案与成本（`?page=deploy`）**：
   - **3 大技术路线 × 多档预算配置**：CPU 大内存异构（EPYC + DDR5，个人满血主流）、桌面统一内存（Mac Studio 512G / NVIDIA DGX Spark 1–4 台自由切换 / DGX Station GB300 748G 原生无损）、企业多卡集群（8×H20 / 8×H200）。
   - 动态 SVG 硬件架构流向图、全档位成本天梯、三维定位散点图（成本 × 速度 × 精度），以及与官方 `deepseek-flash` API 的 5 年同模型回本曲线。
2. **版本演进与硬件寿命分析（`?page=analysis`）**：
   - `V4-Flash` → `V4.1-Flash` → `-1017` → `-1214` 演进时间线与跑分跃升（Terminal-Bench 4.1 39.2% → 61.1%、OSWorld V2.1 83.3%）。
   - 三代开源满血（V3/R1 671B vs V4.1-Flash-1214 ~510GB vs V4-Pro 1.6T）显存红线与“顶配硬件抗淘汰”策略。
3. **Coding 模型三维定位（`?page=coding`）**：
   - 将御三家（Claude 5.6 / GPT-6.3 / Gemini 4）与国产头部（DeepSeek-V4.1-Flash-1214 / V4-Pro / Kimi K3.1 Pro / Qwen4 Max / GLM-5.3）放入「API 综合单价 × Terminal-Bench 4.1 × 开源/闭源」三维散点图与对照表，直观标出 V4.1-Flash-1214 所处的高性价比开源生态位。

## 本地预览

```bash
npm run dev
# 访问 http://127.0.0.1:8788/
```

## 部署方式

- **GitHub Pages**：推送到 `main` 分支后，由 `.github/workflows/pages.yml` 自动部署 `public/` 到 [https://shellus.github.io/deepseek-local-cost/](https://shellus.github.io/deepseek-local-cost/)。
- **自托管 / 静态托管**：`public/index.html` 不依赖平台专有能力，可直接部署到 Cloudflare Pages、Nginx、Caddy 或对象存储。

## 许可

Copyright © shellus. MIT License.
