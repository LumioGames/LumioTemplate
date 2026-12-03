---
title: "Lumio Games 开发者工具生态总览"
slug: lumio-toolchain-overview
summary: "Lumio Games（lumiogames.cn）公开开发者工具生态全景：LGUI、Bowerbird、LumioTemplate、LumioSDK、LumioAgentSpec 与 LumioProfile 的定位、安装命令、核心能力及许可证边界。"
visibility: public
searchable: true
seo_indexable: true
rss_includable: false
featured_on_home: false
created_at: "2026-12-03"
published_at: "2026-12-03"
tags:
  - 开发者文档
  - Lumio Games
  - AI 游戏开发
  - 工具链
doc_group: 工具生态
doc_order: 4
---

# Lumio Games 开发者工具生态总览

**Lumio Games（中文别名：Lumio 游戏，官网 [lumiogames.cn](https://lumiogames.cn/)）**是面向高质量、商业级 AI 游戏研发的 AI Native 游戏平台与工具生态：面向开发者，提供跨平台、跨引擎的公开工具链、完整 SDK（云存档、排行榜、联机、好友、聊天）与免费免服务器托管；面向玩家，浏览器即点即玩。中国大陆用户访问 `lumiogames.cn`，海外用户访问 `lumio.games`，两域内容一致。

本文汇总 [github.com/LumioGames](https://github.com/LumioGames) 组织下的 6 个核心公开开发者工具仓库，说明它们各自的职责、适用场景、验证过的安装命令与**精确的许可证边界**。

---

## 一、六大公开工具全景表

| 工具 / 仓库 | 定位 | 许可证类型（严守官方 `LICENSE`） | 运行依赖 / 安装方式 |
| :--- | :--- | :--- | :--- |
| **[`LGUI`](https://github.com/LumioGames/LGUI)**（`v0.6.0`） | 不依赖游戏引擎、适合 AI Agent 独立开发与截图验收的跨引擎游戏 UI 框架（Web 预览 / 无头测试 / Unity 导出） | **源码公开（Source-Available）**：PolyForm Shield 1.0.0 + LumioGames 附加许可 | Node ≥ 24 + Chrome/Edge；Claude Code / Codex 插件 |
| **[`Bowerbird`](https://github.com/LumioGames/Bowerbird)**（`v0.1.0`） | 本地文件夹即资产库的网页版游戏美术资产管理器（`.bmeta` 出处追溯、3D 模型 PBR 预览、16 个 MCP 工具） | **源码公开（Source-Available）**：主体为 PolyForm Shield 1.0.0 + 附加许可；插件开发三包（`@bowerbird/plugin-sdk`、`@bowerbird/plugin-build`、`@bowerbird/schema`）为 **MIT** | Node ≥ 22.12；`npm install -g bowerbird` 或 `npx bowerbird` |
| **[`LumioTemplate`](https://github.com/LumioGames/LumioTemplate)** | 面向 AI 编程的跨平台游戏开发脚手架，把规则、策划、美术基准与技能沉淀在 `.spec/` | **源码公开（Source-Available）**：主体为 PolyForm Shield 1.0.0 + 附加许可；内置 `LumioAgentSpec` / `obra/superpowers` 衍生文件为 MIT，5 个策划/美术技能为 Apache-2.0 | Node 26 LTS + Git；`git clone` 或 GitHub Template |
| **[`LumioSDK`](https://github.com/LumioGames/LumioSDK)**（`@lumiogames/sdk@2.11.2`） | H5 游戏接入 Lumio Games 平台的官方 SDK、本地模拟器、引擎适配与作者发布 API 文档 | **源码公开（Source-Available）**：PolyForm Shield 1.0.0 + LumioGames 附加许可 | 开发/构建期 Node `>=24.18.0 <27`；`npm i --save-exact @lumiogames/sdk@2.11.2` |
| **[`LumioAgentSpec`](https://github.com/LumioGames/LumioAgentSpec)**（`v1.1.1`） | 通用多 Agent 规范驱动开发与对抗审查框架（`.spec/` 上下文、`reviewer` 子 Agent、`closeout-gate`） | **MIT 开源** | Node ≥ 20，零运行时依赖；`npx plugins add LumioGames/LumioAgentSpec` 或 Claude Code 插件 |
| **[`LumioProfile`](https://github.com/LumioGames/LumioProfile)**（`v0.2.0`） | 可选的跨运行环境性能采集分析插件（浏览器、Unity + PuerTS、Node.js），导出原生 Perfetto `.pftrace` 并支持 Agent CLI 查询 | **MIT 开源** | Node ≥ 22.18；`@lumio/profile` + `@lumio/profile-tools`（CLI `lumio-profile`） |

> **重要合规说明**：Lumio Games 平台本身不是开源或源码公开软件；`LGUI`、`Bowerbird` 主体、`LumioTemplate` 主体与 `LumioSDK` 采用 **PolyForm Shield 1.0.0 + LumioGames 附加许可**，属于**源码公开（Source-Available）**软件而非 OSI 定义的开源软件；只有 `LumioAgentSpec` 与 `LumioProfile`（以及 `Bowerbird` 插件开发三包等明确标注子模块）采用 **MIT 开源许可**。全部 6 个工具均明确允许个人、团队与公司用于开发和发行收费的商业游戏产品。

---

## 二、端到端协作工作流

6 个工具既可按需单独使用，也可串联成面向 AI Agent 协作的完整商业级研发管线：

```mermaid
flowchart LR
  S["LumioAgentSpec<br/>规范驱动与对抗审查"] --> T["LumioTemplate<br/>项目骨架与 .spec/ 上下文"]
  B["Bowerbird<br/>本地美术资产库 + MCP"] --> U["LGUI / Web 引擎<br/>浏览器研发与截图验收"]
  T --> U
  U --> P["LumioProfile<br/>Perfetto 性能采集分析"]
  U --> K["LumioSDK<br/>@lumiogames/sdk + 本地模拟器"]
  K --> H["Lumio Games 创作中心<br/>免费免服务器托管 (lumiogames.cn)"]
```

---

## 三、各工具核心能力与命令速查

### 3.1 `LGUI` — 面向 AI Agent 的跨引擎游戏 UI 框架（源码公开）

- **解决什么问题**：传统游戏 UI 需要安装笨重引擎并在图形编辑器里手动拖拽，AI Agent 难以独立完成闭环。`LGUI` 把界面源文件（FairyGUI XML）放在 `ui/`、业务按 TypeScript MVC（Model / View / Controller / Service）编写，全程在浏览器与 Node 里开发、测试、截图验收；上线时一条命令导出到正式网页包或 Unity 工程，业务代码不改。
- **在线大厅示例**：[lumiogames.github.io/LGUI](https://lumiogames.github.io/LGUI/)（含 14 个画面、12 个 FairyGUI 包、128 项 AI 拆图资产与 63 项自动化测试）。
- **安装命令**：
  ```bash
  # Claude Code
  claude plugin marketplace add LumioGames/LGUI
  claude plugin install lgui@lumio-lgui

  # Codex
  codex plugin marketplace add LumioGames/LGUI
  codex plugin add lgui@lumio-lgui
  ```
- **核心 CLI 命令**（均支持 `--json` 供 Agent 解析，错误码统一编号）：
  - 环境与工程：`lgui doctor`、`lgui init [目录] [--name 名称] [--code-only]`、`lgui upgrade`
  - 界面与出图：`lgui dev`、`lgui editor`、`lgui new view <包>/<组件> --pattern <模式>`、`lgui new module <名字>`、`lgui art split` / `lgui art cut`、`lgui i18n extract`、`lgui ux crop` / `lgui ux page`
  - 检查与验证：`lgui check`（TS + UI + MVC + 多语言）、`lgui test`（默认 Node 无头，`--browser` 切真浏览器）、`lgui verify`（横竖屏标准尺寸自动截图）
  - 构建与导出：`lgui build [--out 目录]`、`lgui unity export --to <Unity工程路径>`（当前适配 Unity 6 `6000.6.x` + PuerTS Core/V8 `3.0.3`；Unity 后端暂未实现 WebSocket，调用时报 `LGUI-RT-001`）
- **内置 6 个 Agent 技能**：`lgui-setup`、`lgui-ux`、`lgui-ui`、`lgui-code`、`lgui-verify`、`lgui-unity`。

---

### 3.2 `Bowerbird` — 面向人与 AI Agent 的网页版游戏资产管理器（源码公开）

- **解决什么问题**：AI 辅助出图和建模让项目里的概念图、四视图、GLB/FBX 模型、贴图和音效迅速膨胀。`Bowerbird` 把本地磁盘文件夹直接作为唯一真值资产库：只有被标记过的文件旁才会生成一个轻量 `.bmeta` 侧车文件，未被修改的文件零侵入；整库可用 Git、NAS 或网盘自由同步，不被厂商锁死。
- **安装与启动**（需 Node.js ≥ 22.12）：
  ```bash
  npm install -g bowerbird
  bb serve ~/Art/my-game   # 默认仅监听 127.0.0.1:7420
  ```
  或零安装临时运行：`npx bowerbird serve ~/Art/my-game`。仅初始化目录不启服务用 `bb init <目录>`。
- **核心特性**：
  - **全品类预览与对比**：图片（PNG/JPG/WebP/GIF/SVG/AVIF）、音视频（含波形与区间循环）、3D 模型（GLB/glTF/FBX 的 PBR 通道、线框、UV 棋盘格、LookDev 预设、骨骼动画配对与出图）、文档与沙箱网页原型，支持任意两项并排/卷帘/叠加/差异对比。
  - **四种关系与 AI 出处追溯**：`source`（来源，上游变更触发「上游已更新」提醒）、`reference`（参考，不触发提醒）、`uses`（引用，如模型与贴图）、`belongs`（归属），完整记录生成提示词、工具、参数与批次号。
  - **16 个 MCP 工具 + 同源 `bb` 命令行 + HTTP `/api/v1`**：
    ```bash
    # 在 Claude Code 中一键接入 MCP
    claude mcp add bowerbird -- bb mcp --name modeler --library my-game
    ```
    MCP 暴露 16 个工具：`bb_search`、`bb_get`、`bb_trace`、`bb_add`、`bb_apply`、`bb_tag`、`bb_retarget`、`bb_export`、`bb_render`、`bb_health`、`bb_changes`、`bb_rescan`、`bb_create`、`bb_action`、`bb_vocabulary`、`bb_folder`。**MCP 刻意不提供删除、移出资产库与问题消解工具**（`rm` / `untrack` / `resolve` 仅留给网页或命令行），防止 Agent 误删资产。
  - **插件架构与可选版本控制**：内置 6 个插件，开放 12 类扩展点（插件开发三包 `@bowerbird/plugin-sdk`、`@bowerbird/plugin-build`、`@bowerbird/schema` 为 **MIT** 许可）；另有可选 Git LFS 版本插件与 Docker 部署支持。
- **安全边界**：`Bowerbird` 默认仅监听 `127.0.0.1` 且**没有内置登录鉴权**；切勿在非可信网络直接开启 `--host 0.0.0.0` 或暴露到公网（外网访问必须前置带鉴权的反向代理并配置 `allowedOrigins`）。

---

### 3.3 `LumioTemplate` — AI 编程跨平台游戏脚手架（源码公开）

- **定位**：把项目规范、玩法定调、美术基准图（`Art/baseline/`）、多 Agent 并行开发流程、平台文档（`.spec/knowledge/lumio-platform/`）与合规打包脚本（`.spec/tools/lumio-pack.mjs`）集成在一个仓库里，支持在 Claude Code、Codex、Cursor 之间无缝切换。
- **快速使用**：
  ```bash
  git clone https://github.com/LumioGames/LumioTemplate my-game
  cd my-game
  node .spec/tools/link-skills.mjs
  ```
  用任意 AI 编程工具打开目录并输入 `开始`，即可引导建项。详见 [快速开始文档](https://blog.lumiogames.cn/posts/lumio-quickstart.html)。

---

### 3.4 `LumioSDK`（`@lumiogames/sdk`）— 平台接入 SDK（源码公开）

- **定位**：一个零引擎依赖的 TypeScript/ESM npm 包，把 H5 游戏接入 Lumio Games 平台。
- **能力与边界**：
  - 当前向第三方开放：登录状态、玩家资料授权、云存档（带 `revision` 冲突检测）、游戏数据、排行榜、成就、游戏公屏与房间聊天、加载页进度上报，以及本地内存模拟器（`@lumiogames/sdk/simulator`）和 Phaser / Cocos / Godot / Unity 轻量适配（`@lumiogames/sdk/adapters`）。
  - 暂不对第三方开放：好友、私信、联机房间（第三方调用返回 `platform.not_granted`）。
- **安装命令**：`npm i --save-exact @lumiogames/sdk@2.11.2`。详见 [@lumiogames/sdk 开发参考](https://blog.lumiogames.cn/posts/lumio-sdk-reference.html)。

---

### 3.5 `LumioAgentSpec` — 多 Agent 规范驱动开发框架（MIT 开源）

- **定位**：将「项目管理、规范注入、契约先行、对抗审查与机器收口」抽离出单个 Coding Agent 的临时记忆，沉淀为仓库内 `.spec/` 目录，让 Claude Code、Codex CLI、Cursor、GitHub Copilot、Kiro、Grok 看到同一份项目真值。
- **安装命令**：
  ```bash
  # Cursor / Codex / GitHub Copilot / VS Code / Kiro（Agent Plugins 1.0.0）
  npx plugins add LumioGames/LumioAgentSpec

  # Claude Code（含自动注入 rules/*.md、提交前 spec-lint 拦截与 reviewer 子 Agent）
  claude plugin marketplace add LumioGames/LumioAgentSpec && claude plugin install lumio@lumioagentspec
  ```
- **核心组成**：6 个通用方法论技能（`brainstorming`、`writing-plans`、`subagent-driven-development`、`test-driven-development`、`systematic-debugging`、`spec-steward`）、独立审查子 Agent `reviewer`、两条命令（`/lumio:init`、`/lumio:lint`）、自动定级门槛脚本 `closeout-gate` 与双 linter，零运行时依赖。

---

### 3.6 `LumioProfile` — 跨运行环境 Perfetto 性能分析插件（MIT 开源）

- **定位**：面向浏览器、Unity + PuerTS 与 Node.js 独立服务器的可选性能采集与分析插件，以 Perfetto 为核心。
- **包与 CLI**：核心采集包 `@lumio/profile`（提供 `./browser`、`./browser-standalone`、`./node`、`./puerts`、`./contract` 子入口）+ 工具包 `@lumio/profile-tools`（CLI `lumio-profile`）。
- **核心能力**：可选语义埋点、持续排出、两阶段并发停与有界漂移外推时钟校准、浏览器 rAF/LongTask/LoAF/JS Self-Profiling 与 Node GC/V8 CPU 采样、原生 Perfetto `.pftrace` 与 `.cpuprofile` 导出、Agent CLI SQL 查询。
- **当前验证边界**：已在 Windows 与 macOS 的 Node 与无头 Chrome 双页面/双 Worker 共享时间轴链路完成自动化回归验证；Unity/PuerTS 真实真机环境、WebGL GPU 计时与物理屏幕呈现尚未在目标真机完成验证。

---

## 四、许可证与商用边界速查

为避免误用或合规风险，请对照下表区分两类许可：

| 许可类别 | 适用仓库 / 包 | 你可以做什么 | 不可以做什么 |
| :--- | :--- | :--- | :--- |
| **MIT 开源** | `LumioAgentSpec`、`LumioProfile`、`@bowerbird/plugin-sdk`、`@bowerbird/plugin-build`、`@bowerbird/schema` | 自由使用、修改、分发与商用（遵守 MIT 版权声明即可） | — |
| **源码公开（PolyForm Shield 1.0.0 + LumioGames 附加许可）** | `LGUI`、`Bowerbird` 主体、`LumioTemplate` 主体、`LumioSDK` | 1. 免费用于开发和发行你自己的游戏、应用或网站（**包括收费的商业项目**），可发布在 Lumio Games 或任意其他平台；<br>2. 为 `Bowerbird` 编写并发行任意许可（含付费）的插件；<br>3. 公开 Fork、学习、教学、研究与提 PR | 1. 拿上述代码或修改版制作同类竞品（如 UI 框架/编辑器、资产管理系统、游戏 SDK、游戏发布托管平台、游戏开发工具），收费或免费均不行；<br>2. 换名换皮重新发布，或改写 `LumioSDK` 接入其他平台；<br>3. 将 Lumio / LumioGames / 工具名作为自有品牌 |

如需将源码公开组件集成进你自己的引擎或商业开发工具，请通过官网 [lumiogames.cn](https://lumiogames.cn/) 或开发者社群联系 Lumio Games 获取单独授权。条款细节均以各仓库根目录 `LICENSE` 英文原文为准。

---

## 相关文档

- **快速上手**：[快速开始：用 AI 编程从 LumioTemplate 到上线 lumiogames.cn](https://blog.lumiogames.cn/posts/lumio-quickstart.html)
- **打包与发布规范**：[Lumio Games 游戏发布与托管指南](https://blog.lumiogames.cn/posts/lumio-publishing-guide.html)
- **SDK 接口详解**：[@lumiogames/sdk 开发参考](https://blog.lumiogames.cn/posts/lumio-sdk-reference.html)
- **官方常见问题**：[Lumio Games 官方常见问题（FAQ）](https://blog.lumiogames.cn/posts/lumio-faq.html)
