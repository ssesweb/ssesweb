<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img src="./assets/hero-dark.svg" width="100%" alt="Quiet_Phoenix (@ssesweb) — LocalMCP 作者" />
  </picture>
</p>

<p align="center">
  <a href="https://localmcp.net"><img src="https://img.shields.io/badge/Flagship-localmcp.net-dfb053?style=flat-square&labelColor=151412" alt="LocalMCP 官网" /></a>
  <a href="https://quietphoenix.top"><img src="https://img.shields.io/badge/Blog-%E5%B9%BD%E5%87%A4%E8%AE%B0-151412?style=flat-square&labelColor=2a2722" alt="个人博客 幽凤记" /></a>
  <a href="https://x.com/sses_alain"><img src="https://img.shields.io/badge/X-@sses__alain-151412?style=flat-square&labelColor=2a2722" alt="X @sses_alain" /></a>
  <a href="https://www.npmjs.com/package/localmcp-cli"><img src="https://img.shields.io/npm/v/localmcp-cli?style=flat-square&label=npm%20localmcp-cli&color=dfb053&labelColor=151412" alt="npm localmcp-cli" /></a>
  <a href="https://skillhub.cn/skills/localmcp"><img src="https://img.shields.io/badge/SkillHub-localmcp-151412?style=flat-square&labelColor=dfb053" alt="SkillHub localmcp" /></a>
  <a href="https://github.com/ssesweb/local-mcp/stargazers"><img src="https://img.shields.io/github/stars/ssesweb/local-mcp?style=flat-square&label=LocalMCP%20Stars&color=dfb053&labelColor=151412" alt="LocalMCP Stars" /></a>
</p>

<p align="center">
  深圳全栈 AI &amp; RPA 工程师 · <a href="https://localmcp.net">LocalMCP</a> 作者。专注构建本地优先的基础设施，连接云端大模型、本地编程智能体与真实桌面及生产工作流。<br />
  <sub>Full-stack AI &amp; RPA engineer in Shenzhen · Building local-first multi-agent orchestration, Agent Skills &amp; practical open-source tools</sub>
</p>

<br />

## 专注方向 <sub>What I Build</sub>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/pillars-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/pillars-light.svg" />
    <img src="./assets/pillars-dark.svg" width="100%" alt="四大工程支柱：多智能体与 MCP、工作流转 Skill、AI 视觉与电商、全栈实践" />
  </picture>
</p>

<br />

## 旗舰项目 <sub>Flagship Project</sub>

### [LocalMCP](https://github.com/ssesweb/local-mcp) — 零服务端多智能体编排与本地 MCP 运行时

> **官网**：[localmcp.net](https://localmcp.net) · **AI 文档**：[localmcp.net/llms.txt](https://localmcp.net/llms.txt) · **CLI**：`npx localmcp-cli` · **协议**：Apache-2.0

<p>
  <a href="https://github.com/ssesweb/local-mcp/releases/latest"><img src="https://raw.githubusercontent.com/ssesweb/local-mcp/main/docs/badges/version.svg" alt="LocalMCP 最新版本" /></a>
  <img src="https://raw.githubusercontent.com/ssesweb/local-mcp/main/docs/badges/platform.svg" alt="支持平台" />
  <a href="https://github.com/ssesweb/local-mcp/actions/workflows/ci.yml"><img src="https://github.com/ssesweb/local-mcp/actions/workflows/ci.yml/badge.svg" alt="LocalMCP CI" /></a>
  <a href="https://github.com/ssesweb/local-mcp/stargazers"><img src="https://img.shields.io/github/stars/ssesweb/local-mcp?style=flat&color=dfb053&labelColor=151412" alt="Stars" /></a>
  <a href="https://github.com/ssesweb/local-mcp/network/members"><img src="https://img.shields.io/github/forks/ssesweb/local-mcp?style=flat&color=a39b8b&labelColor=151412" alt="Forks" /></a>
</p>

- **免登录智能隧道（Zero-Login Smart Tunneling）**：零中心服务器，通过脱敏临时密钥将云端 Gemini、ChatGPT 及远程 MCP 客户端直连本机。
- **67+ 引擎统一编排**：覆盖 Antigravity、Codex、Claude Code、DeepSeek Harness、OpenCode、ZCode、Cursor 及 50+ ACP CLI，支持统一发现、跨会话派发（`agent_dispatch` / `agent_result`）与额度可视化。
- **五断点远程工作台（Remote Workbench）**：适配手机、平板与桌面的 Web 驾驶舱，内置毫秒级会话检索、文件预览/编辑、Range 媒体流播放与交互式终端。
- **原生系统原语**：基于 Windows Everything IPC / macOS Spotlight 的毫秒级本地检索、免 SSH 的 `expose_port` 端口映射，以及非侵入式后台桌面 UI 操控（Cua）。

<br />

## 精选开源项目 <sub>Selected Open-Source Projects</sub>

### AI 智能体、MCP 与 Skills

| 项目 | 技术栈 | 简介 |
| :--- | :--- | :--- |
| **[local-mcp](https://github.com/ssesweb/local-mcp)** | `JavaScript` `Electron` `Node.js` | 面向 67+ AI 引擎的零服务端多智能体编排与本地系统 MCP 运行时（[官网](https://localmcp.net)） |
| **[dsh-deepseek-mode](https://github.com/ssesweb/dsh-deepseek-mode)** | `JavaScript` `DSH Plugin` | DeepSeek Harness 的 DeepSeek 网页风格模式插件，提供输入区快捷开关、Agent 预设与按会话联网开关（已收录于 [`awesome-dsh-plugin`](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)） |
| **[generate-amazon-image-set](https://github.com/ssesweb/generate-amazon-image-set)** | `Agent Skill` | 端到端亚马逊主图、副图及 PC/移动端 A+ 视觉套图策划、提示词架构与质检 Skill |

### 图像处理、Web 工具与自动化

| 项目 | 技术栈 | 简介 |
| :--- | :--- | :--- |
| **[preview_raw_image](https://github.com/ssesweb/preview_raw_image)** | `HTML` `JavaScript` | 纯浏览器端相机 RAW 预览提取（`CR3/CR2/NEF/ARW/DNG`）与 EXIF 信息查看工具 |
| **[sitemap_to_markdown](https://github.com/ssesweb/sitemap_to_markdown)** | `Python` `FastAPI` `WebSocket` | 异步 `sitemap.xml` 解析与高并发网页转 Markdown 导出器，附带实时进度 Web 界面 |
| **[vivo-car-launcher](https://github.com/ssesweb/vivo-car-launcher)** | `Java` `Android` `Shizuku` | `CarStarter` — 面向 vivo Jovi inCar 的手机端应用启动器与虚拟副屏投射探索工具 |
| **[Canvas-Image-Resize-with-Background-Crop-and-Aspect-Ratio-Options](https://github.com/ssesweb/Canvas-Image-Resize-with-Background-Crop-and-Aspect-Ratio-Options)** | `HTML` `Canvas` | 本地优先的拖拽式图片尺寸调整工具，支持背景填充、比例预设与剪贴板即时导出 |
| **[Chrome-Password-Combining-Utility](https://github.com/ssesweb/Chrome-Password-Combining-Utility)** | `JavaScript` | 纯前端浏览器 CSV 密码表合并与冲突处理工具（[在线体验](https://ssesweb.github.io/Chrome-Password-Combining-Utility/)） |
| **[macOS-Bing-Wallpaper-Setter](https://github.com/ssesweb/macOS-Bing-Wallpaper-Setter)** | `Shell` `macOS` | 轻量级 macOS 每日必应壁纸自动切换脚本，支持多显示器同步更新 |

<details>
<summary><strong>更多实验项目与 ComfyUI / Bot 生态</strong> <sub>More Experiments</sub></summary>

<br />

| 项目 | 技术栈 | 说明 |
| :--- | :--- | :--- |
| **[ComfyUI-API-Client-Easy](https://github.com/ssesweb/ComfyUI-API-Client-Easy)** | `Python` | 轻量级 ComfyUI 图像处理工作流 Python 调用客户端 |
| **[comfyui-fish-speech-plugin](https://github.com/ssesweb/comfyui-fish-speech-plugin)** | `Python` | 面向 ComfyUI 的 Fish Speech 语音合成（TTS）集成节点 |
| **[koishi-plugin-comfyui-lumi](https://github.com/ssesweb/koishi-plugin-comfyui-lumi)** | `TypeScript` | 连接 ComfyUI 视觉生成能力的 Koishi 聊天机器人插件 |
| **[Easy_photopea_api](https://github.com/ssesweb/Easy_photopea_api)** | `Python` | 面向 Photopea 自动化工作流的简洁 Python 封装 |
| **[Camera-photo-classification-tool](https://github.com/ssesweb/Camera-photo-classification-tool)** | `JavaScript` | 纯本地浏览器相机照片筛选与分类工具（[在线体验](https://ssesweb.github.io/Camera-photo-classification-tool/)） |

</details>

<br />

## 工程栈与工作流 <sub>Engineering Stack &amp; Workflow</sub>

| 领域 | 工具与实践 |
| :--- | :--- |
| **编程语言** | `JavaScript` · `TypeScript` · `Python` · `SQL` · `Shell` · `HTML / CSS` · `Java` |
| **AI 与智能体** | `MCP` · `多智能体编排` · `Agent Skills` · `ComfyUI` · `多模态流水线` · `本地 LLM / NPU` |
| **应用与基建** | `Electron` · `Node.js` · `React / Vite` · `FastAPI` · `Docker` · `Cloudflare (DNS / Workers / Tunnel)` · `FRP` · `Nginx` · `RPA` |
| **日常工作流** | 在本地编排的 `20+` 智能体运行时（`Antigravity`、`Codex`、`Claude Code`、`DeepSeek Harness`、`OpenCode`、`ZCode`、`Cursor`）间协同编码，结合并行 `git worktree` 推进发布线，并将高频会话模式沉淀为可复用的跨引擎 Skills |
| **上游贡献** | [`awesome-dsh-plugin`](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)（已合入 `dsh-deepseek-mode`） · [`WeChatBridge`](https://github.com/freestylefly/WeChatBridge)（Windows ZIP 恢复与自愈能力） |

<br />

---

<p align="center">
  <a href="https://localmcp.net">LocalMCP</a> ·
  <a href="https://quietphoenix.top">博客（幽凤记）</a> ·
  <a href="https://x.com/sses_alain">X (@sses_alain)</a> ·
  <a href="https://skillhub.cn/skills/localmcp">SkillHub</a> ·
  <a href="https://github.com/ssesweb?tab=repositories">全部仓库</a>
</p>
