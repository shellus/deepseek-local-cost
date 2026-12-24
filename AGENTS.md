# AGENTS.md

本项目为纯静态单页可视化看板，核心源码位于 `public/index.html`。

## 目录与入口

- `public/index.html`：单文件零外部依赖前端页面（HTML + CSS + 原生 JS + 动态 SVG）。
- `.github/workflows/pages.yml`：推送 `main` 时自动部署到 GitHub Pages。
- `package.json`：本地预览入口 `npm run dev`。

## 开发与校验

- 本地预览：`npm run dev`（监听 `127.0.0.1:8788`）。
- 修改 `<script>` 后需校验 JS 语法无误（例如使用 `node` 提取 `<script>` 并 `new Function(...)` 校验）。
- 涉及模型参数、硬件报价与官方 API 价格更新时，须交叉核验官方定价或公开渠道报价，并在页面底部折叠区更新核验日期与口径说明。

## 发布与边界

- 本仓库为公开仓库，严禁提交任何私有域名、内网 IP、端口、密钥或个人环境配置。
- 公开在线入口为 GitHub Pages（`https://shellus.github.io/deepseek-local-cost/`）。
