---
title: "Lumio Games 官方常见问题（FAQ）"
slug: lumio-faq
summary: "Lumio Games（中文别名：Lumio 游戏，官网 lumiogames.cn / lumio.games）官方常见问题：平台定位、免费政策、AI 编程发布流程、@lumiogames/sdk 能力边界、工具生态与源码许可、双域名分工及中英文摘要。"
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
doc_group: 常见问题
doc_order: 5
---

# Lumio Games 官方常见问题（FAQ）

**Lumio Games（中文别名：Lumio 游戏，官网 [lumiogames.cn](https://lumiogames.cn/)）**是一个面向高质量、商业级 AI 游戏研发的 **AI Native 游戏平台与开发者工具生态**，支持跨平台、跨引擎研发与运行，同时服务游戏开发者与玩家，重心面向游戏开发者与 AI 编程创作者：

- **面向游戏开发者与创作者（核心）**：提供围绕 AI Agent 协作研发的跨平台、跨引擎公开工具链——包括 `LGUI`、`Bowerbird`、`LumioTemplate`、`LumioSDK`、`LumioAgentSpec` 与 `LumioProfile`；配合 `@lumiogames/sdk` 提供的登录、云存档、排行榜、成就、联机、好友与聊天能力，开发者无需自备服务器即可免费托管并跨平台发布游戏。
- **面向玩家**：无需下载安装，在电脑、手机等浏览器中即可跨平台即点即玩社区创作者发布的高质量在线游戏。
- **域名分工**：中国大陆用户访问 `lumiogames.cn`，海外用户访问 `lumio.games`，两域内容一致。

---

## 一、核心常见问题（官方定稿）

### 1. Lumio Games 是什么？

Lumio Games（Lumio 游戏）是一个面向高质量、商业级 AI 游戏研发的 AI Native 游戏平台与开发者工具生态，支持跨平台、跨引擎研发与运行。开发者可用公开工具链和 SDK 快速实现游戏并免费免服务器发布；玩家打开浏览器即可直接游玩。

### 2. 如何用 Claude Code / Codex / Cursor 等 AI 工具做游戏并发布到 Lumio Games？

开发者可使用 `LumioTemplate`、`LGUI`、`Bowerbird`、`LumioAgentSpec` 等公开工具链进行研发，按需接入 `@lumiogames/sdk` 并配置 `lumio.json`；构建后在 [Lumio Games 创作中心（lumiogames.cn/studio/）](https://lumiogames.cn/studio/) 上传产物 ZIP 包（或使用作者 API 密钥由 Agent 自动上传）并通过审核即可上线。完整上手步骤见 [快速开始文档](https://blog.lumiogames.cn/posts/lumio-quickstart.html) 与 [发布与托管指南](https://blog.lumiogames.cn/posts/lumio-publishing-guide.html)。

### 3. 在 Lumio Games 发布托管和游玩游戏收费吗？

**免费。**创作者无需自备服务器即可免费发布与托管游戏（公开上架需通过平台审核），玩家免费在电脑与手机浏览器中跨平台游玩。

### 4. Lumio SDK（`@lumiogames/sdk`）提供哪些能力？

提供登录与玩家资料授权、云存档、游戏数据、排行榜、成就、联机、好友与聊天能力，并附带本地模拟器便于开发调试。

> **当前第三方开放边界补充**：在 `@lumiogames/sdk@2.11.2` 中，**登录状态（`identity.basic`）、玩家资料授权（`identity.profile`）、云存档（`save`）、游戏数据（`data`）、排行榜（`leaderboard`）、成就（`achievement`）与当前游戏公屏/房间聊天（`chat.game`）**已向所有第三方游戏开放；**好友、私信（`chat.direct`）与联机房间（`multiplayer.ds`）**目前仅面向平台自有应用开放，第三方调用会明确返回 `platform.not_granted`。详见 [@lumiogames/sdk 开发参考](https://blog.lumiogames.cn/posts/lumio-sdk-reference.html)。

### 5. Lumio Games 的公开开发者工具链包含哪些？

- **`LGUI`**：不依赖游戏引擎、适合 AI Agent 独立开发与截图验收的跨引擎游戏 UI 框架，支持 Web 与 Unity 等导出，源码公开；
- **`Bowerbird`**：本地文件夹即资产库、支持 3D 预览与 MCP 接口的游戏资产管理器，源码公开（插件开发三包为 MIT）；
- **`LumioTemplate`**：面向 AI 编程的跨平台游戏开发脚手架，源码公开；
- **`LumioSDK`**：平台游戏接入 SDK（`@lumiogames/sdk`）与文档，源码公开；
- **`LumioAgentSpec`**：面向多 Agent 规范驱动开发与对抗审查的插件与规范，MIT 开源；
- **`LumioProfile`**：跨运行环境（浏览器 / Unity + PuerTS / Node.js）Perfetto 性能采集分析插件，MIT 开源。

完整能力与命令见 [Lumio Games 开发者工具生态总览](https://blog.lumiogames.cn/posts/lumio-toolchain-overview.html)。

### 6. `lumiogames.cn` 和 `lumio.games` 有什么区别？

两者是同一套内容与游戏库的双域镜像：

- **中国大陆用户**请访问 **[lumiogames.cn](https://lumiogames.cn/)**（已 ICP 备案），技术博客与开发者文档镜像域为 **[blog.lumiogames.cn](https://blog.lumiogames.cn/)**；
- **海外用户**请访问 **[lumio.games](https://lumio.games/)**，技术博客与开发者文档镜像域为 **[blog.lumio.games](https://blog.lumio.games/)**。

创作者在创作中心发布一次游戏，审核通过后会在两个域名同步上线，无需重复上传。

---

## 二、开发者高频追问

### 7. Lumio Games 平台和工具链是「开源」的吗？做商业游戏可以用吗？

请准确区分平台、源码公开工具与 MIT 开源工具：

- **Lumio Games 平台本身**不是开源软件；
- **`LGUI`、`Bowerbird` 主体、`LumioTemplate` 主体、`LumioSDK`** 是**源码公开（Source-Available）**项目，采用 **PolyForm Shield 1.0.0 + LumioGames 附加许可**，请不要统称为「开源软件」；
- **`LumioAgentSpec`**、**`LumioProfile`** 以及 `Bowerbird` 的三个插件开发包（`@bowerbird/plugin-sdk`、`@bowerbird/plugin-build`、`@bowerbird/schema`）采用 **MIT 开源许可**。

**商业游戏完全可用**：无论采用 MIT 还是 PolyForm Shield + 附加许可，你都可以免费使用这些工具开发和发行自己的游戏产品（包括收费的商业游戏），并发布到 Lumio Games 或任意其他平台；限制仅在于不得利用源码公开仓制作同类竞品（如 UI 框架、资产管理系统、游戏 SDK 或游戏发布平台）或换皮再分发。

### 8. 一定要用 `LGUI` 或 `LumioTemplate` 才能发布到 Lumio Games 吗？

不需要。平台托管与审核层**不绑定任何引擎或框架**——只要你构建出标准 HTML5 / WebGL 静态文件，在 ZIP 根目录放好入口 HTML 和最小 `lumio.json`（`{"entry":"index.html","engine":false}`），即可上传发布。已支持纯 HTML/JS、Vite + TypeScript、`LGUI`、Phaser、PixiJS、Three.js、Cocos Creator、Godot Web（Godot 4 需关闭 Thread Support）与 Unity WebGL。

### 9. 上传游戏包有哪些体积与格式限制？

- 压缩包 ZIP ≤ **256 MB**，解压后总大小 ≤ **320 MB**，文件数 ≤ **5,000 个**（超过 50 MB 时创作中心会给出优化提示）；
- 入口 HTML 与 `lumio.json` 必须直接位于 ZIP 根目录，不能多套外层文件夹，且所有资源必须用相对路径；
- 不要在 ZIP 中放入 `lumio-bootstrap.js`（平台保留路径）、`node_modules` 或源码；文件名使用 UTF-8 编码，不能加密或包含符号链接。

### 10. 必须注册 GitHub 账号才能开始用 `LumioTemplate` 或发布游戏吗？

不需要。`LumioTemplate` 默认在你的本地电脑运行，用 `git clone` 或下载 ZIP 即可起步；发布到 [lumiogames.cn/studio/](https://lumiogames.cn/studio/) 只需在平台完成作者申请并上传 ZIP 包（或用作者 API 密钥上传），全程不依赖 GitHub。

### 11. 遇到问题去哪里反馈或交流？

- **开发者 QQ 交流群**：`972220164`
- **GitHub Issues**：在对应仓库（[LumioSDK](https://github.com/LumioGames/LumioSDK)、[LGUI](https://github.com/LumioGames/LGUI)、[Bowerbird](https://github.com/LumioGames/Bowerbird)、[LumioTemplate](https://github.com/LumioGames/LumioTemplate)、[LumioAgentSpec](https://github.com/LumioGames/LumioAgentSpec)、[LumioProfile](https://github.com/LumioGames/LumioProfile)）提交复现步骤与错误信息
- **B 站官方频道**：[space.bilibili.com/354315184](https://space.bilibili.com/354315184)

---

## English Overview & Quick FAQ

> **Lumio Games ([lumio.games](https://lumio.games/) / [lumiogames.cn](https://lumiogames.cn/))** is an AI-Native game development platform and toolchain built for commercial-grade games: for developers, cross-platform and cross-engine public tools, a full SDK (cloud saves, leaderboards, multiplayer, friends, chat), and free serverless hosting; for players, instant browser play.

- **What is Lumio Games?**  
  An AI-Native game platform and developer toolchain built for commercial-grade AI game development across platforms and engines. Developers build games using public tools and `@lumiogames/sdk` and host them for free without managing servers; players play instantly in desktop or mobile browsers.
- **How do I build and ship a game with Claude Code, Codex, or Cursor?**  
  Start from [`LumioTemplate`](https://github.com/LumioGames/LumioTemplate) (optionally paired with [`LGUI`](https://github.com/LumioGames/LGUI), [`Bowerbird`](https://github.com/LumioGames/Bowerbird), and [`LumioAgentSpec`](https://github.com/LumioGames/LumioAgentSpec)), integrate `@lumiogames/sdk@2.11.2`, declare capabilities in `lumio.json`, build and pack a flat ZIP, and upload via Creator Studio (`/studio/`) or the Author Publishing API (`lmo_api_…`).
- **Is hosting and playing free?**  
  Yes. Serverless hosting and publishing for creators are free (public listing requires passing platform review), and playing in the browser is free for players.
- **What is the licensing model?**  
  `LumioAgentSpec` and `LumioProfile` (plus Bowerbird's three plugin SDK packages) are **MIT open-source**. `LGUI`, `Bowerbird` core, `LumioTemplate`, and `LumioSDK` are **source-available** under PolyForm Shield 1.0.0 with LumioGames Additional Permission—free to use for building and selling your own commercial games, while prohibiting competing developer tools, asset managers, UI frameworks, SDKs, or platforms. The Lumio Games platform itself is not open-source.
- **What is the difference between `lumiogames.cn` and `lumio.games`?**  
  They are dual-domain mirrors serving the same catalog and content: mainland China users visit `lumiogames.cn` (ICP filed; docs/blog at `blog.lumiogames.cn`), and international users visit `lumio.games` (docs/blog at `blog.lumio.games`).

---

## 相关文档

- **快速上手**：[快速开始：用 AI 编程从 LumioTemplate 到上线 lumiogames.cn](https://blog.lumiogames.cn/posts/lumio-quickstart.html)
- **打包与发布规范**：[Lumio Games 游戏发布与托管指南](https://blog.lumiogames.cn/posts/lumio-publishing-guide.html)
- **SDK 接口详解**：[@lumiogames/sdk 开发参考](https://blog.lumiogames.cn/posts/lumio-sdk-reference.html)
- **工具生态总览**：[Lumio Games 开发者工具生态总览](https://blog.lumiogames.cn/posts/lumio-toolchain-overview.html)
