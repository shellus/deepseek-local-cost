# AGENTS.md

本项目为聚焦 **DeepSeek-V4.1-Flash-1214** 的纯静态三页可视化看板，核心源码位于 `public/index.html`。

## 页面与路由约定

- 通过 URL query `?page=deploy|analysis|coding` 切换三页视图，支持浏览器前进/后退与刷新恢复，并在无 query 时从 `localStorage` 恢复上次页签。
- 提供深色/浅色两套统一 CSS 变量主题。

## 开发与校验

- 本地预览：`npm run dev`（监听 `127.0.0.1:8788`）。
- 修改 `<script>` 后须使用 `node` 提取 `<script>` 做 `new Function(...)` 语法校验。
- 模型参数、开源状态、跑分与价格必须经官方或权威公开源核验，严禁编造或凭单源推断。

## 发布与边界

- 本仓库为公开仓库，严禁提交任何私有域名、内网 IP、端口、密钥或个人环境配置。
- 公开在线入口为 GitHub Pages（`https://shellus.github.io/deepseek-local-cost/`）。
