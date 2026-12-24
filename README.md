# DeepSeek 本地部署 · 方案 × 满血度 × 成本看板

在线体验（GitHub Pages）：**[https://shellus.github.io/deepseek-local-cost/](https://shellus.github.io/deepseek-local-cost/)**

一个零外部依赖、纯静态单页的交互式可视化看板，用来直观对比 DeepSeek 本地部署的 **4 大技术路线、多档预算配置、模型满血度（蒸馏非满血 / 满血 671B Q4 / 满血 671B 原生 FP8）** 以及与官方 API 的 5 年盈亏平衡点。

## 核心内容

- **4 大路线 × 多级预算切换**：
  - **路线 1 · 消费级显卡（蒸馏非满血）**：二手 3090/4060Ti → 单卡 4090/5090（个人小模型主流） → 双卡 4090/5090
  - **路线 2 · CPU 大内存异构（满血 671B Q4）**：二手 EPYC 7003+DDR4 → 单路 EPYC 9004+768G DDR5（个人满血主流） → 双路 EPYC+1TB DDR5
  - **路线 3 · 桌面统一/一致性内存**：NVIDIA DGX Spark（支持 1–4 台自由切换互联） / Apple Mac Studio M3 Ultra 512G / NVIDIA DGX Station GB300 (748G)
  - **路线 4 · 企业 8 卡集群（满血原生 FP8）**：月租试水 → 买断 8×H20 141G（企业私有化主流） → 买断 8×H200 141G
- **动态 SVG 硬件架构流向图**：切换不同路线与预算等级，直观展示显存、系统内存、NVLink-C2C、ConnectX-7 与 NVLink 的数据流与瓶颈。
- **三维定位与成本天梯**：支持对数/线性比例切换、一键「只看满血 671B」过滤，以及「成本 × 速度 × 满血度」三维散点图与显存红线标尺。
- **5 年盈亏平衡测算器**：拖动日均 Token 消耗量滑块，实时绘制本地部署 vs 官方 `deepseek-flash` / `deepseek-v4-pro` API 累计成本曲线与回本点。

## 本地预览

项目为纯静态 HTML（位于 `public/index.html`），无需构建步骤：

```bash
npm run dev
# 访问 http://127.0.0.1:8788/
```

## 部署方式

- **GitHub Pages**：推送到 `main` 分支后，由 `.github/workflows/pages.yml` 自动部署 `public/` 到 [https://shellus.github.io/deepseek-local-cost/](https://shellus.github.io/deepseek-local-cost/)。
- **自托管 / 其他静态托管**：`public/index.html` 不依赖任何平台专有能力，可直接部署到 Cloudflare Pages、Nginx、Caddy 或对象存储。

## 许可

Copyright © shellus. MIT License.
