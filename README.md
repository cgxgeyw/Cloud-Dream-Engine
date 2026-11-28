# Yunmeng Engine（云梦引擎）

> 离线优先的桌面与移动端 AI 叙事游戏引擎。创作世界、角色、规则和自定义界面，让世界主控与角色在本地持久化记忆中持续运行。

> [世界包开发指南](docs/world-package-guide-v3.md) · [叙事 RPG 世界包制作手册](docs/world-package-rpg-cookbook.md)

<p align="center">
  <img src="https://github.com/user-attachments/assets/25ae1d57-5e2b-478c-902b-628dad463876" alt="Yunmeng Engine world editor and runtime" width="820">
</p>

<p align="center">
  <em>English</em> · <a href="#中文说明">中文</a>
</p>

---

## What it is

Yunmeng Engine is a [Tauri](https://tauri.app/) + React + Rust/SQLite application for creating and playing **LLM-driven narrative games**. A world defines its setting, characters, rules, attributes, memory model and game interface. A world director reads player input, updates authoritative state, selects speakers and advances the story; characters answer through their own prompts, memories and tool permissions.

The memory system keeps original events permanently while giving each model a bounded, relevant context. Depending on the world configuration, a turn can include recent visible dialogue, hybrid keyword/vector recall, summaries, knowledge-base passages and an OAG projection. OAG stores world-defined objects, temporal attributes, relationships, events and knowledge boundaries, so a character can reason about what they know without receiving the full database.

> **Privacy and offline-first:** the application, world data, memories and generated assets stay on your machine. Bring any OpenAI-compatible text endpoint and an optional image-generation endpoint; API keys are configured locally.

## Core capabilities

- **World and character authoring:** backgrounds, prompt modules, attributes, maps, opening state, visual assets and per-character configuration.
- **Permanent, isolated memory:** original events remain stored; visible dialogue, summaries, semantic recall and OAG are composed into bounded model context.
- **World-defined ontology:** each world declares its own object types, attributes and relationships. The engine provides validation, persistence, visibility projection and queries, not a fixed genre schema.
- **Director and character tools:** scene changes, player-character switching, structured interactions, knowledge search, OAG queries and dedicated background/portrait generation use one permission system.
- **Custom desktop and mobile interfaces:** each platform has an independent HTML/CSS entry running in a sandboxed iframe, with a narrow `world` SDK for state, actions, storage and declared platform features.
- **Portable world packs:** ZIP packages contain world data, characters, UI sources, assets, tools, knowledge and optional OAG canon. Runtime session data and secrets are not exported.
- **Local visual pipeline:** upload or generate backgrounds and portraits, register them in the world library, and let the director select existing assets even when image generation is disabled.
- **Traceable execution:** inspect the exact prompt, memory sources, tool calls, state writeback and errors from the debug interface.

## World packs

A world pack is a declarative content bundle, not a native plugin. The current format is `dream-world-package` version 10 with UI runtime 3: separate desktop and mobile HTML entries, raw stylesheets, optional sandboxed JavaScript logic, world-scoped `records` / `kv` storage, embedded MCP tools, per-world platform declarations and optional OAG files.

See the [world package developer guide](docs/world-package-guide-v3.md) for the exact manifest, file layout, schemas, SDK and release checklist. For narrative RPG design, start with the [authoring cookbook](docs/world-package-rpg-cookbook.md).

## Architecture at a glance

```text
World pack / world editor
  -> world definition, characters, UI, assets, tools, ontology
  -> local SQLite + asset storage

Player input
  -> turn context: visible dialogue + summaries + semantic recall + OAG
  -> world director -> structured writeback and tool calls
  -> character responses -> narration -> session snapshot
  -> sandboxed desktop/mobile world UI
```

Key directories:

- `frontend/src/pages/` — world editor, settings, knowledge, debug and game pages
- `frontend/src/gameUiRuntime/` — world UI components, actions and capability bridge
- `frontend/src/worldFrame/` — sandboxed iframe and logic Worker runtime
- `src-tauri/src/services/game_engine/` — director, characters, memory and orchestration
- `src-tauri/src/services/oag/` — ontology, canon, projection, queries and turn writes
- `src-tauri/src/services/world_package.rs` — world pack validation, import and export
- `src-tauri/src/services/assets/` — image generation and visual asset resolution
- `src-tauri/src/db/` — SQLite schema, migrations, repositories and seeds

## Tech stack

| Layer | Stack |
|---|---|
| Shell | Tauri 2 (Windows desktop, Android) |
| Frontend | React 19 + TypeScript + Vite |
| Backend | Rust |
| Storage | SQLite |
| Memory | Hybrid keyword/vector recall + world-defined OAG |
| LLM | OpenAI-compatible text and image-generation endpoints; A1111 for local Stable Diffusion |

## Quick start

**Prerequisites:** [Rust](https://www.rust-lang.org/tools/install) stable, [Node.js](https://nodejs.org/) 20.19+ or 22.12+, and the [Tauri 2 prerequisites](https://tauri.app/start/prerequisites/) for your OS.

```bash
npm run frontend:install
npm run tauri:dev
```

Open **Settings**, add a text model, then create or import a world. Image generation is optional; existing backgrounds and portraits remain usable without it.

## Status

Early and actively developed. Expect rapid changes. Issues and feedback are welcome.

## License

[MIT](LICENSE) © 2026 Dream Narrative Engine

---

<a name="中文说明"></a>

## 中文说明

**云梦引擎（Yunmeng Engine）** 是一个基于 Tauri + React + Rust/SQLite 的离线优先桌面/移动端引擎，用来创作和游玩**由大模型驱动的叙事游戏**。世界定义设定、角色、规则、属性、记忆模型和游戏界面；世界主控解析玩家输入、写回权威状态、选择发言者并推进剧情，角色使用各自的提示词、记忆和工具权限回应。

记忆系统永久保存原始事件，但只向模型提供有界且相关的上下文。根据世界配置，每回合可以组合近期可见对话、关键词与向量混合召回、总结、知识库片段和 OAG 投影。OAG 保存由世界包定义的对象、时态属性、关系、事件和知识边界，让角色能够基于“自己知道什么”进行推理，而不需要接收整个数据库。

> **隐私与离线优先：** 应用、世界数据、记忆和生成资源都保存在本机。文本模型使用任意 OpenAI 兼容端点；生图支持 OpenAI 兼容接口或本地 A1111，均需自行配置模型与地址，不会预置可用生图模型；密钥在本地配置。

### 核心能力

- **世界与角色编辑：** 背景、提示词模块、属性、地图、开场状态、视觉资源和角色配置。
- **永久且隔离的记忆：** 原始事件不删除，模型上下文由可见对话、总结、语义召回和 OAG 按需组合。
- **世界自定义本体：** 每个世界声明自己的对象类型、属性和关系；引擎负责校验、存储、可见性投影与查询，不固定题材 schema。
- **主控与角色工具：** 切场景、切玩家角色、结构化交互、知识检索、OAG 查询以及专用背景/立绘生图统一走工具权限系统。
- **桌面与移动双界面：** 两端各自拥有独立 HTML/CSS 入口，运行在隔离 iframe 中，只通过受限 `world` SDK 使用状态、动作、存储和已声明平台能力。
- **可分享世界包：** ZIP 包含世界数据、角色、UI 源码、资源、工具、知识和可选 OAG Canon；不导出运行时会话数据与密钥。
- **本地视觉链路：** 上传或生成背景与立绘，登记进世界资源库；关闭生图后，主控仍可选用已有图片。
- **可追踪执行：** 调试界面可检查实际提示词、记忆来源、工具调用、状态写回和错误。

### 世界包

世界包是声明式内容包，不是原生插件。当前格式为 `dream-world-package` version 10、UI runtime 3，使用独立的桌面与移动 HTML 入口、原始样式表、可选沙箱 JavaScript 逻辑、世界隔离的 `records` / `kv` 存储、内嵌 MCP 工具、按世界声明的平台能力，以及可选的 OAG 文件。

完整字段、SDK 和发布检查见[世界包开发指南](docs/world-package-guide-v3.md)。设计剧情、冒险或角色扮演世界时，先读[叙事 RPG 世界包制作手册](docs/world-package-rpg-cookbook.md)。

### 架构概览

```text
世界包 / 世界编辑器
  -> 世界定义、角色、UI、资源、工具、本体
  -> 本地 SQLite 与资源存储

玩家输入
  -> 回合上下文：可见对话 + 总结 + 语义召回 + OAG
  -> 世界主控 -> 结构化写回与工具调用
  -> 角色回应 -> 旁白 -> 会话快照
  -> 沙箱化桌面/移动世界 UI
```

主要目录：

- `frontend/src/pages/`：世界编辑器、设置、知识库、调试和游戏页面
- `frontend/src/gameUiRuntime/`：世界 UI 组件、动作和能力桥
- `frontend/src/worldFrame/`：沙箱 iframe 与逻辑 Worker
- `src-tauri/src/services/game_engine/`：主控、角色、记忆与编排
- `src-tauri/src/services/oag/`：本体、Canon、投影、查询与回合写入
- `src-tauri/src/services/world_package.rs`：世界包校验、导入与导出
- `src-tauri/src/services/assets/`：生图与视觉资源解析
- `src-tauri/src/db/`：SQLite 结构、迁移、仓库与种子数据

### 技术栈

| 层 | 技术 |
|---|---|
| 应用壳 | Tauri 2（Windows 桌面、Android） |
| 前端 | React 19 + TypeScript + Vite |
| 后端 | Rust |
| 存储 | SQLite |
| 记忆 | 关键词/向量混合召回 + 世界自定义 OAG |
| 模型 | OpenAI 兼容文本与生图接口；本地 A1111（均需自行配置） |

### 快速开始

**前置：** [Rust](https://www.rust-lang.org/tools/install) stable、[Node.js](https://nodejs.org/) 20.19+ 或 22.12+，以及对应系统的 [Tauri 2 环境](https://tauri.app/start/prerequisites/)。

```bash
npm run frontend:install
npm run tauri:dev
```

启动后在**设置**中添加文本模型，再创建或导入世界。生图模型可选；未配置生图时仍可使用已有背景和立绘。

### 状态

项目处于早期、活跃开发中，变化较快。欢迎 issue 与反馈。

### 许可证

[MIT](LICENSE) © 2026 Dream Narrative Engine
