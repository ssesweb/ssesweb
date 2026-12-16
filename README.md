<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img src="./assets/hero-dark.svg" width="100%" alt="Quiet_Phoenix (@ssesweb) — Creator of LocalMCP" />
  </picture>
</p>

<p align="center">
  <a href="https://localmcp.net"><img src="https://img.shields.io/badge/Flagship-localmcp.net-dfb053?style=flat-square&labelColor=151412" alt="LocalMCP Official Website" /></a>
  <a href="https://quietphoenix.top"><img src="https://img.shields.io/badge/Blog-%E5%B9%BD%E5%87%A4%E8%AE%B0-151412?style=flat-square&labelColor=2a2722" alt="Personal Blog" /></a>
  <a href="https://x.com/sses_alain"><img src="https://img.shields.io/badge/X-@sses__alain-151412?style=flat-square&labelColor=2a2722" alt="X @sses_alain" /></a>
  <a href="https://www.npmjs.com/package/localmcp-cli"><img src="https://img.shields.io/npm/v/localmcp-cli?style=flat-square&label=npm%20localmcp-cli&color=dfb053&labelColor=151412" alt="npm localmcp-cli" /></a>
  <a href="https://skillhub.cn/skills/localmcp"><img src="https://img.shields.io/badge/SkillHub-localmcp-151412?style=flat-square&labelColor=dfb053" alt="SkillHub" /></a>
  <a href="https://github.com/ssesweb/local-mcp/stargazers"><img src="https://img.shields.io/github/stars/ssesweb/local-mcp?style=flat-square&label=LocalMCP%20Stars&color=dfb053&labelColor=151412" alt="LocalMCP Stars" /></a>
</p>

<p align="center">
  Full-stack AI &amp; RPA engineer in Shenzhen. Building local-first infrastructure that connects cloud LLMs, local coding agents, and real desktop &amp; production workflows.<br />
  <sub>深圳全栈 AI &amp; RPA 工程师 · <a href="https://localmcp.net">LocalMCP</a> 作者 · 专注多智能体本地编排、Agent Skill 工程化与高效开源工具</sub>
</p>

<br />

## What I Build

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/pillars-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/pillars-light.svg" />
    <img src="./assets/pillars-dark.svg" width="100%" alt="Four Engineering Pillars: Multi-Agent & MCP, Workflows to Skills, AI Imaging & E-Com, Full-Stack Tinkering" />
  </picture>
</p>

<br />

## Flagship Project

### [LocalMCP](https://github.com/ssesweb/local-mcp) — Zero-Server Multi-Agent Orchestration & Local MCP Runtime

> **Website**: [localmcp.net](https://localmcp.net) · **AI Docs**: [localmcp.net/llms.txt](https://localmcp.net/llms.txt) · **CLI**: `npx localmcp-cli` · **License**: Apache-2.0

<p>
  <a href="https://github.com/ssesweb/local-mcp/releases/latest"><img src="https://raw.githubusercontent.com/ssesweb/local-mcp/main/docs/badges/version.svg" alt="LocalMCP latest version" /></a>
  <img src="https://raw.githubusercontent.com/ssesweb/local-mcp/main/docs/badges/platform.svg" alt="Supported platforms" />
  <a href="https://github.com/ssesweb/local-mcp/actions/workflows/ci.yml"><img src="https://github.com/ssesweb/local-mcp/actions/workflows/ci.yml/badge.svg" alt="LocalMCP CI" /></a>
  <a href="https://github.com/ssesweb/local-mcp/stargazers"><img src="https://img.shields.io/github/stars/ssesweb/local-mcp?style=flat&color=dfb053&labelColor=151412" alt="Stars" /></a>
  <a href="https://github.com/ssesweb/local-mcp/network/members"><img src="https://img.shields.io/github/forks/ssesweb/local-mcp?style=flat&color=a39b8b&labelColor=151412" alt="Forks" /></a>
</p>

- **Zero-Login Smart Tunneling**: Connect Cloud Gemini, ChatGPT, and remote MCP clients directly to your local machine with zero central server and masked ephemeral keys.
- **67+ Engine Orchestration**: Unified discovery, cross-session dispatch (`agent_dispatch` / `agent_result`), and quota visibility across Antigravity, Codex, Claude Code, DeepSeek Harness, OpenCode, ZCode, Cursor, and 50+ ACP CLIs.
- **5-Breakpoint Remote Workbench**: Mobile, tablet, and desktop web cockpit with millisecond session search, file preview/editing, range media streaming, and interactive terminal.
- **Native System Primitives**: Millisecond local search via Windows Everything IPC / macOS Spotlight, SSH-free `expose_port`, and non-intrusive background desktop UI control (Cua).

<br />

## Selected Open-Source Projects

### AI Agents, MCP & Skills

| Project | Stack | What It Does |
| :--- | :--- | :--- |
| **[local-mcp](https://github.com/ssesweb/local-mcp)** | `JavaScript` `Electron` `Node.js` | Zero-server multi-agent orchestration across 67+ AI engines & local system MCP runtime ([Website](https://localmcp.net)) |
| **[dsh-deepseek-mode](https://github.com/ssesweb/dsh-deepseek-mode)** | `JavaScript` `DSH Plugin` | DeepSeek web-style mode for DeepSeek Harness — composer toggles, agent preset & per-session web-search gate (featured in [`awesome-dsh-plugin`](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)) |
| **[generate-amazon-image-set](https://github.com/ssesweb/generate-amazon-image-set)** | `Agent Skill` | End-to-end Amazon Main, Listing & PC/Mobile A+ visual suite planning, prompt architecture, and QA skill |

### Imaging, Web Utilities & Automation

| Project | Stack | What It Does |
| :--- | :--- | :--- |
| **[preview_raw_image](https://github.com/ssesweb/preview_raw_image)** | `HTML` `JavaScript` | Browser-based camera RAW preview extraction (`CR3/CR2/NEF/ARW/DNG`) and EXIF inspector |
| **[sitemap_to_markdown](https://github.com/ssesweb/sitemap_to_markdown)** | `Python` `FastAPI` `WebSocket` | Async `sitemap.xml` parser & concurrent web-to-Markdown exporter with real-time progress UI |
| **[vivo-car-launcher](https://github.com/ssesweb/vivo-car-launcher)** | `Java` `Android` `Shizuku` | `CarStarter` — phone-side app launcher & virtual-display projection explorer for vivo Jovi inCar |
| **[Canvas-Image-Resize-with-Background-Crop-and-Aspect-Ratio-Options](https://github.com/ssesweb/Canvas-Image-Resize-with-Background-Crop-and-Aspect-Ratio-Options)** | `HTML` `Canvas` | Local-first drag-and-drop image resizer with background fill, aspect-ratio presets & instant clipboard export |
| **[Chrome-Password-Combining-Utility](https://github.com/ssesweb/Chrome-Password-Combining-Utility)** | `JavaScript` | Pure client-side browser CSV password merger & conflict resolver ([Live](https://ssesweb.github.io/Chrome-Password-Combining-Utility/)) |
| **[macOS-Bing-Wallpaper-Setter](https://github.com/ssesweb/macOS-Bing-Wallpaper-Setter)** | `Shell` `macOS` | Lightweight daily Bing wallpaper automation across all connected macOS displays |

<details>
<summary><strong>More Experiments &amp; ComfyUI / Bot Ecosystem</strong></summary>

<br />

| Project | Stack | Notes |
| :--- | :--- | :--- |
| **[ComfyUI-API-Client-Easy](https://github.com/ssesweb/ComfyUI-API-Client-Easy)** | `Python` | Lightweight Python client for invoking ComfyUI image-processing workflows |
| **[comfyui-fish-speech-plugin](https://github.com/ssesweb/comfyui-fish-speech-plugin)** | `Python` | Fish Speech TTS integration node for ComfyUI |
| **[koishi-plugin-comfyui-lumi](https://github.com/ssesweb/koishi-plugin-comfyui-lumi)** | `TypeScript` | Koishi chatbot plugin bridging ComfyUI visual generation |
| **[Easy_photopea_api](https://github.com/ssesweb/Easy_photopea_api)** | `Python` | Simple Python wrapper for automated Photopea workflows |
| **[Camera-photo-classification-tool](https://github.com/ssesweb/Camera-photo-classification-tool)** | `JavaScript` | Local browser photo screening & classification tool ([Live](https://ssesweb.github.io/Camera-photo-classification-tool/)) |

</details>

<br />

## Engineering Stack & Workflow

| Area | Tools & Practices |
| :--- | :--- |
| **Languages** | `JavaScript` · `TypeScript` · `Python` · `SQL` · `Shell` · `HTML / CSS` · `Java` |
| **AI & Agents** | `MCP` · `Multi-Agent Orchestration` · `Agent Skills` · `ComfyUI` · `Multimodal Pipelines` · `Local LLM / NPU` |
| **Apps & Infra** | `Electron` · `Node.js` · `React / Vite` · `FastAPI` · `Docker` · `Cloudflare (DNS / Workers / Tunnel)` · `FRP` · `Nginx` · `RPA` |
| **Daily Rig** | Multi-engine coding across `20+` locally orchestrated agent runtimes (`Antigravity`, `Codex`, `Claude Code`, `DeepSeek Harness`, `OpenCode`, `ZCode`, `Cursor`), parallel `git worktree` release trains, and turning recurring session patterns into reusable cross-engine Skills |
| **Upstream PRs** | [`awesome-dsh-plugin`](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) (`dsh-deepseek-mode` merged) · [`WeChatBridge`](https://github.com/freestylefly/WeChatBridge) (Windows ZIP recovery & self-healing) |

<br />

---

<p align="center">
  <a href="https://localmcp.net">LocalMCP</a> ·
  <a href="https://quietphoenix.top">Blog (幽凤记)</a> ·
  <a href="https://x.com/sses_alain">X (@sses_alain)</a> ·
  <a href="https://skillhub.cn/skills/localmcp">SkillHub</a> ·
  <a href="https://github.com/ssesweb?tab=repositories">All Repositories</a>
</p>
