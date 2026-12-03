---
title: "快速开始：用 AI 编程从 LumioTemplate 到上线 lumiogames.cn"
slug: lumio-quickstart
summary: "面向 AI 编程创作者的 Lumio Games（lumiogames.cn）快速上手指南：从环境准备、LumioTemplate 建项、LGUI 或 Vite 接入 @lumiogames/sdk 本地模拟器，到打包上传与审核上线。"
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
doc_group: 入门指南
doc_order: 1
---

# 快速开始：用 AI 编程从 LumioTemplate 到上线 lumiogames.cn

**Lumio Games（中文别名：Lumio 游戏，官网 [lumiogames.cn](https://lumiogames.cn/)）**是面向高质量、商业级 AI 游戏研发的 AI Native 游戏平台与工具生态：面向开发者，提供跨平台、跨引擎的公开工具链、完整 SDK（云存档、排行榜、联机、好友、聊天）与免费免服务器托管；面向玩家，浏览器即点即玩。中国大陆用户访问 `lumiogames.cn`，海外用户访问 `lumio.games`，两域内容一致。

本文带你用 **Claude Code、Codex 或 Cursor** 等 AI 编程工具，基于源码公开的游戏项目脚手架 `LumioTemplate`，从本地初始化、接入 `@lumiogames/sdk`、本地模拟器验证，一路走到打包发布上线 `lumiogames.cn`。

---

## 一、环境要求

不需要 GitHub 账号，项目默认只保存在本地电脑；发布到 Lumio Games 也不依赖 GitHub。

| 软件 | 版本要求 | 说明 |
| :--- | :--- | :--- |
| **Node.js** | **Node 26 LTS**（见 `LumioTemplate` 根目录 `.node-version`） | `@lumiogames/sdk@2.11.2` 支持 `>=24.18.0 <27`（Node 24 与 Node 26 均可，暂不支持 27+）；`LGUI` 要求 Node ≥ 24 |
| **Git** | 近期任意稳定版 | 用于本地存档、回退、对比改动与多 Agent 并行工作树 |
| **浏览器** | Chrome 或 Edge（使用 `LGUI` 时必需） | 用于 `LGUI` 实时预览、浏览器测试与多分辨率截图验收 |

检查本机环境：

```bash
node -v
git --version
```

> 若本机尚未安装 Node 或 Git，使用 `LumioTemplate` 时可以直接让 AI Agent 征得你同意后按内置指南 `.spec/knowledge/lumio-platform/environment.md` 从官方渠道安装（Windows 用 `winget`，macOS 用 `nodejs.org` 官方 `.pkg` 与 `xcode-select --install`）。

---

## 二、第一步：用 `LumioTemplate` 初始化项目

[`LumioTemplate`](https://github.com/LumioGames/LumioTemplate) 将玩法设计、美术风格基准、代码红线、开发进度和平台知识库统一沉淀在仓库的 `.spec/` 目录中，**Claude Code、Codex、Cursor** 等工具共用同一套上下文，可以随时切换 Agent 而不丢进度。

### 方式 A：直接让 AI Agent 建项（推荐）

在 Claude Code、Codex 或 Cursor 对话中发送：

```text
用 https://github.com/LumioGames/LumioTemplate 帮我建一个游戏项目
```

Agent 会自动检查 Node 与 Git 版本、克隆模板、建立本地技能链接并引导你完成初始化。

### 方式 B：手动克隆并链接技能

```bash
git clone https://github.com/LumioGames/LumioTemplate my-lumio-game
cd my-lumio-game
node .spec/tools/link-skills.mjs
```

`link-skills.mjs` 会在本地建立 `.claude/skills`、`.claude/agents` 与 `.agents/skills` 三条链接（不提交到 Git；Windows 下创建目录联接，不需要管理员权限或开发者模式），让 Claude Code 与 Codex 自动发现 `.spec/skills/` 里的全部开发技能。

随后用你的 AI 编程工具打开 `my-lumio-game`，输入 **`开始`**。Agent 会询问游戏类型、发布目标等几个问题，自动搭建 `Client/`、`Config/`、`Art/` 目录与项目规范。之后可以直接用自然语言驱动各阶段工作流：

- `我们来定玩法` — 策划定调与最小可玩版本（MVP）设计
- `我们来定美术方向` — 制定风格词与 `Art/baseline/` 美术基准库
- `帮我建工程` — 搭建客户端工程并多 Agent 并行实现功能
- `接上 Lumio SDK` / `打包发布` — 接入 `@lumiogames/sdk` 并输出合规 ZIP 包

---

## 三、第二步：搭建客户端工程并接入 `@lumiogames/sdk`

你可以按项目界面复杂度二选一：**路线 A（使用 `LGUI` 游戏 UI 框架）** 或 **路线 B（轻量 Vite + TypeScript 工程，适合纯 Canvas / Phaser / PixiJS / Three.js）**。

### 路线 A：使用 `LGUI` 做游戏界面（推荐中重度界面与跨 Unity 项目）

[`LGUI`](https://github.com/LumioGames/LGUI) 是 Lumio Games 出品的跨引擎游戏 UI 框架（源码公开），不依赖游戏引擎即可在浏览器里做界面、写 TypeScript MVC 逻辑、跑无头测试和横竖屏截图验收，后续还可通过 `lgui unity export` 导出到 Unity。

1. **安装 LGUI 插件**：
   - Claude Code：
     ```bash
     claude plugin marketplace add LumioGames/LGUI
     claude plugin install lgui@lumio-lgui
     ```
   - Codex：
     ```bash
     codex plugin marketplace add LumioGames/LGUI
     codex plugin add lgui@lumio-lgui
     ```
   - 其他客户端：`git clone --depth 1 https://github.com/LumioGames/LGUI`，将仓库内 `plugin/` 作为插件目录，命令行入口为 `node <插件目录>/tools/lgui.mjs`。

2. **检查环境并在 `Client/app` 初始化工程**：
   在 `LumioTemplate` 仓库根目录执行（内置包装脚本 `.spec/tools/lgui.mjs` 会自动定位最新版本的 LGUI 插件）：
   ```bash
   node .spec/tools/lgui.mjs doctor
   node .spec/tools/lgui.mjs init Client/app --name my-lumio-game
   cd Client/app
   npm i --save-exact @lumiogames/sdk@2.11.2
   ```

3. **在 `Client/app/package.json` 补齐常用脚本**：
   ```json
   {
     "scripts": {
       "lgui": "node ../../.spec/tools/lgui.mjs",
       "check": "node ../../.spec/tools/lgui.mjs check",
       "test": "node ../../.spec/tools/lgui.mjs test",
       "verify": "node ../../.spec/tools/lgui.mjs verify",
       "dev": "node ../../.spec/tools/lgui.mjs dev",
       "build": "node ../../.spec/tools/lgui-build-web.mjs . dist",
       "pack": "node ../../.spec/tools/lumio-pack.mjs dist ../../Builds/lumio-platform/my-lumio-game.zip"
     }
   }
   ```
   > LGUI `0.6.0` 也已内置 `lgui build` 命令（默认输出到 `dist/`），若项目未使用 `LumioTemplate` 过渡脚本，可直接运行 `lgui build` 并在产物根目录放入 `lumio.json`。

4. **通过 MVC Service 封装 `@lumiogames/sdk`**：
   利用 `LGUI` 构建期常量 `LGUI_DEV` 隔离本地模拟器与正式平台连接（正式构建时模拟器代码会被剔除）：
   ```ts
   // Client/app/src/modules/lumio/LumioService.ts
   import { connectLumioFromLaunch, type LumioSdk } from '@lumiogames/sdk';

   declare const LGUI_DEV: boolean;

   export class RealLumioService {
     #sdk: Promise<LumioSdk> | undefined;

     #connect(): Promise<LumioSdk> {
       this.#sdk ??= LGUI_DEV
         ? import('@lumiogames/sdk/simulator').then(
             ({ createLumioSimulator }) =>
               createLumioSimulator({ gameKey: 'g-abcdefghij', versionId: 'local' }) as unknown as Promise<LumioSdk>,
           )
         : connectLumioFromLaunch();
       return this.#sdk;
     }
   }
   ```

5. **本地预览、检查与截图验收**：
   ```bash
   npm run dev     # 打开 http://127.0.0.1:4173/（请使用 127.0.0.1）
   npm run check   # TypeScript、UI、MVC 与多语言规范检查
   npm test        # Node 无头流程测试（--browser 可切真浏览器）
   npm run verify  # 手机 / 平板 / 电脑横竖屏自动截图验收
   ```

---

### 路线 B：Vite + TypeScript 轻量工程（适合纯 Canvas / Phaser / PixiJS / Three.js）

1. **创建目录与依赖**：
   ```bash
   mkdir -p Client/app/src Client/app/public
   cd Client/app
   ```
   写入 `Client/app/package.json`：
   ```json
   {
     "name": "my-lumio-game",
     "private": true,
     "type": "module",
     "scripts": {
       "dev": "vite",
       "build": "tsc --noEmit && vite build",
       "pack": "node ../../.spec/tools/lumio-pack.mjs dist ../../Builds/lumio-platform/my-lumio-game.zip"
     }
   }
   ```
   安装锁定版本依赖：
   ```bash
   npm i --save-exact @lumiogames/sdk@2.11.2
   npm i -D --save-exact vite@7.3.7 typescript@5.9.3
   ```

2. **配置相对资源路径（关键）**：
   游戏在 Lumio Games 平台运行于 `https://<作品号>.lumiogame.com/<版本>/index.html`，**禁止以 `/` 开头的绝对资源路径**。在 `Client/app/vite.config.ts` 中务必设置 `base: './'`：
   ```ts
   import { defineConfig } from 'vite';

   export default defineConfig({ base: './' });
   ```

3. **准备 `Client/app/public/lumio.json`**：
   构建时 `public/` 会原样复制到 `dist/` 根目录。最小云存档 + 排行榜声明示例：
   ```json
   {
     "entry": "index.html",
     "engine": false,
     "capabilities": ["identity.basic", "save", "data", "leaderboard"],
     "data": {
       "fields": {
         "bestScore": {
           "type": "int",
           "min": 0,
           "max": 999999,
           "writer": "player",
           "visibility": "public",
           "leaderboard": { "order": "desc", "maxSubmitPerMinute": 6 }
         }
       },
       "slots": {
         "progress": { "maxBytes": 32768, "maxKeys": 128, "maxDepth": 6, "writer": "player", "visibility": "self" }
       }
     }
   }
   ```

4. **编写 `Client/app/src/lumio.ts`（构建开关区分模拟器与线上平台）**：
   ```ts
   import { connectLumioFromLaunch, type LumioSdk } from '@lumiogames/sdk';

   export function connectLumio(): Promise<LumioSdk> {
     return import.meta.env.DEV
       ? import('@lumiogames/sdk/simulator').then(
           ({ createLumioSimulator }) =>
             createLumioSimulator({ gameKey: 'g-abcdefghij', versionId: 'local' }) as unknown as Promise<LumioSdk>,
         )
       : connectLumioFromLaunch();
   }
   ```
   > **硬性红线**：生产环境调用 `connectLumioFromLaunch()` 失败时必须展示明确错误提示，**严禁在运行时静默降级回本地模拟器**。

5. **本地运行验证**：
   ```bash
   npm run dev
   ```
   本地模拟器完全在内存中运行，不联网、不要求登录，所有返回结果都会带 `simulated: true`。

---

## 四、第三步：构建、自检并打成平台合规 ZIP

在 `Client/app/` 目录执行：

```bash
npm run build
npm run pack
```

打包完成后做两项快速核验：

1. **确认产物包里不含本地模拟器代码**：
   ```bash
   # Vite 路线检查 dist/assets/*.js；LGUI 路线检查 dist/app.js
   grep -c simulated_friend dist/assets/*.js || true
   ```
   结果必须为 `0`。
2. **确认 ZIP 根目录结构**：`lumio-pack.mjs` 会自动校验以下红线，若不符合将直接报错中断：
   - `index.html` 与 `lumio.json` 位于 ZIP 最外层（不要多套一层项目文件夹）；
   - 包内**不包含** `lumio-bootstrap.js`（该路径由平台保留）；
   - 无 `node_modules`、源码或符号链接，且路径均为相对路径。

生成的发布包位于 `Builds/lumio-platform/<英文短名>.zip`。

---

## 五、第四步：上传发布到 Lumio Games 创作中心

发布前请先登录 **[Lumio Games 创作中心（lumiogames.cn/studio/）](https://lumiogames.cn/studio/)** 完成作者申请。免费发布与托管支持两种方式：

### 方式 A：网页手动上传（适合首次发布）

1. 打开 [https://lumiogames.cn/studio/games/new](https://lumiogames.cn/studio/games/new) 创建作品，填写标题、一句话介绍（40 字以内）、分类、横竖屏方向并上传 16:9 封面图。
2. 进入作品「版本」页，选择 `Builds/lumio-platform/<英文短名>.zip`，填版本号（如 `1.0.0`）与更新说明，点击「上传版本」。
3. 等待平台自动解压与包检查完成后，选中草稿版本并点击「提交审核」。
4. 审核通过后即自动上线，玩家打开浏览器访问 `https://lumiogames.cn/g/<slug>`（海外访问 `https://lumio.games/g/<slug>`）即可即点即玩。

### 方式 B：用作者 API 密钥让 AI Agent 自动发布

在创作中心「[作者 API 密钥](https://lumiogames.cn/studio/settings/credentials)」页面新建格式为 `lmo_api_...` 的密钥，写入本机环境变量 `LUMIO_API_KEY`（**绝不写入代码、仓库或 ZIP 包**），即可让 Agent 按标准 REST 流程完成创建作品、上传包体、更新资料、提交审核与确认上线。完整接口步骤见下一篇发布指南。

---

## 下一步阅读

- **发布规范与作者 API 详解**：[Lumio Games 游戏发布与托管指南](https://blog.lumiogames.cn/posts/lumio-publishing-guide.html)
- **完整 SDK 接口与代码示例**：[@lumiogames/sdk 开发参考](https://blog.lumiogames.cn/posts/lumio-sdk-reference.html)
- **工具链与许可证全景**：[Lumio Games 开发者工具生态总览](https://blog.lumiogames.cn/posts/lumio-toolchain-overview.html)
- **常见疑问速查**：[Lumio Games 官方常见问题（FAQ）](https://blog.lumiogames.cn/posts/lumio-faq.html)
- **开发者交流群**：QQ 群 `972220164` · [Lumio Games GitHub 组织](https://github.com/LumioGames)
