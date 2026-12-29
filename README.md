<div align="center">

<a href="https://lumiogames.cn/studio/"><img src=".github/readme/hero.zh-CN.svg" width="100%" alt="Lumio Games 出品 · LumioTemplate：用 AI 做游戏，从一句开始起步"></a>

**[LGUI](https://github.com/LumioGames/LGUI)** &nbsp;·&nbsp; **[Lumio SDK](https://github.com/LumioGames/LumioSDK)** &nbsp;·&nbsp; [English](README.en.md) &nbsp;·&nbsp; 简体中文

[![LumioGames 出品](https://img.shields.io/badge/LumioGames-%E5%87%BA%E5%93%81-6659DB?style=flat-square&labelColor=171C34&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMDAgMTAwIiB3aWR0aD0iOTYiIGhlaWdodD0iOTYiPjxkZWZzPjxsaW5lYXJHcmFkaWVudCBpZD0iZyIgeDE9IjAiIHkxPSIwIiB4Mj0iMSIgeTI9IjEiPjxzdG9wIG9mZnNldD0iMCIgc3RvcC1jb2xvcj0iIzY2NTlkYiIvPjxzdG9wIG9mZnNldD0iMSIgc3RvcC1jb2xvcj0iIzlhYTZmZiIvPjwvbGluZWFyR3JhZGllbnQ%2BPC9kZWZzPjxyZWN0IHdpZHRoPSIxMDAiIGhlaWdodD0iMTAwIiByeD0iMjkiIGZpbGw9InVybCgjZykiLz48cmVjdCB4PSIyNSIgeT0iMjIiIHdpZHRoPSIxNiIgaGVpZ2h0PSIxNiIgcng9IjQiIGZpbGw9IiNmZmYiLz48cmVjdCB4PSIyNSIgeT0iNDIiIHdpZHRoPSIxNiIgaGVpZ2h0PSIxNiIgcng9IjQiIGZpbGw9IiNmZmYiLz48cmVjdCB4PSIyNSIgeT0iNjIiIHdpZHRoPSIxNiIgaGVpZ2h0PSIxNiIgcng9IjQiIGZpbGw9IiNmZmYiLz48cmVjdCB4PSI0NSIgeT0iNjIiIHdpZHRoPSIxNiIgaGVpZ2h0PSIxNiIgcng9IjQiIGZpbGw9IiNmZmYiIGZpbGwtb3BhY2l0eT0iLjYiLz48cmVjdCB4PSI2NSIgeT0iNjIiIHdpZHRoPSIxNiIgaGVpZ2h0PSIxNiIgcng9IjQiIGZpbGw9IiM1ZGUyYzYiLz48cGF0aCBkPSJNNzAgMTlDNzEuNTYgMjguMSA3My45IDMwLjQ0IDgzIDMyQzczLjkgMzMuNTYgNzEuNTYgMzUuOSA3MCA0NUM2OC40NCAzNS45IDY2LjEgMzMuNTYgNTcgMzJDNjYuMSAzMC40NCA2OC40NCAyOC4xIDcwIDE5WiIgZmlsbD0iI2ZmZiIvPjwvc3ZnPgo%3D)](https://lumiogames.cn/studio/)
[![Use this template](https://img.shields.io/badge/Use%20this%20template-%E4%B8%80%E9%94%AE%E5%A4%8D%E5%88%B6-6659DB?style=flat-square&labelColor=171C34)](https://github.com/LumioGames/LumioTemplate/generate)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-supported-9AA6FF?style=flat-square&labelColor=171C34)](https://docs.anthropic.com/en/docs/claude-code)
[![Codex](https://img.shields.io/badge/Codex-supported-9AA6FF?style=flat-square&labelColor=171C34)](https://github.com/openai/codex)
[![license](https://img.shields.io/badge/license-PolyForm%20Shield%20%2B%20%E9%99%84%E5%8A%A0%E8%AE%B8%E5%8F%AF-AEB5D6?style=flat-square&labelColor=171C34)](#许可)

</div>

<h3 align="center">加入开发者社群 · 访问官网</h3>

<p align="center">
  <a href="https://qm.qq.com/q/PGkXh4tCyQ"><img src=".github/readme/qr-qq.zh-CN.svg" width="250" alt="扫码或点击加入 QQ 交流群 972220164"></a>
  <a href="https://applink.feishu.cn/client/chat/chatter/add_by_link?link_token=b24vf257-5a2b-41ce-935e-bc4ce19dc396"><img src=".github/readme/qr-feishu.zh-CN.svg" width="250" alt="扫码或点击加入飞书话题群 LumioGame 开发者社区"></a>
  <a href="https://lumiogames.cn/studio/"><img src=".github/readme/studio-card.zh-CN.svg" width="250" alt="打开 Lumio Games 开发者中心 lumiogames.cn/studio"></a>
</p>

---

## LumioTemplate 是什么

LumioTemplate 是 [Lumio Games（lumiogames.cn）](https://lumiogames.cn/) 出品的游戏项目模板（源码公开）。它把游戏项目的上下文、规范、进度和开发技能统一写在仓库的 `.spec/` 里——**支持 Claude Code、Codex、Cursor 等所有 AI 编程工具，并且可以随时在不同 Agent 之间无缝切换接着开发**。

| <img src=".github/readme/icon-engine.svg" width="56" alt=""><br>**支持所有 Agent，随时切换** | <img src=".github/readme/icon-start.svg" width="56" alt=""><br>**面向 Agent 的上下文管理** | <img src=".github/readme/icon-memory.svg" width="56" alt=""><br>**配套 LGUI 与 Lumio SDK** |
| :-- | :-- | :-- |
| 遵循统一的仓库规范，**Claude Code、Codex、Cursor** 等符合这套规范的 Agent 全都支持，不用装插件。今天用 Claude 写一半，明天直接换 Codex 接着写，完全不用重新交代。 | 玩法设计、美术风格、代码红线、实现计划和 bug 记录全部沉淀在项目里。不管新开多少次对话、换哪个工具，Agent 每次都能读到最新进度，代码不会越写越乱。 | 内置 Lumio Games 平台完整知识库：用 [LGUI](https://github.com/LumioGames/LGUI) 快速做界面，用 [Lumio SDK](https://github.com/LumioGames/LumioSDK) 接云存档、排行榜和成就，一键打包发到 [Lumio Games](https://lumiogames.cn/studio/)（也支持 Unity、UE 等引擎）。 |

## 推荐使用的功能

打开项目后不用记复杂命令，直接用自然语言跟 Agent 说：

| 功能 | 怎么跟 Agent 说 | 它会帮你做什么 |
| :-- | :-- | :-- |
| **快速建项** | `开始` | 问你几个简单问题（做什么游戏、发到哪等，其余都有默认值），几分钟建好 `Client/`、`Config/`、`Art/` 目录和全套项目文档。 |
| **策划与玩法定调** | `我们来定玩法` | 以策划总监视角给你 2–3 个方向选，定下核心循环和最小可玩版本，写进项目文档供后续写代码时自动参考。 |
| **美术定调与 AI 出图** | `我们来定美术方向`<br>`帮我出主界面 / 角色的图` | 定下配色与固定风格词；出图时自动对照 `Art/baseline/` 基准图库，确保不同时间生成的 UI、角色、场景保持同一画风。 |
| **多 Agent 并行写代码** | `帮我建工程`<br>`做背包和商店功能` | 先提取公共配表与接口契约，再把功能拆成独立任务派给多个子 Agent 并行开发，写完自动跑测试和代码审查。 |
| **接入 SDK 与打包发布** | `接上 Lumio SDK`<br>`打包发布` | 按内置文档接入 `@lumiogames/sdk`（本地模拟器先跑通，再接正式平台），用内置打包脚本生成符合规范的 ZIP，直接上传到[开发者中心](https://lumiogames.cn/studio/)。 |
| **复盘与框架升级** | `复盘一下` / `更新框架` | 把踩过的坑沉淀进 `bug-wall.md` 与项目规范；模板出新版本时一键只更新框架能力，不覆盖你的游戏代码。 |

## 怎么开始

不需要 GitHub 账号，项目默认只存在你自己的电脑上。两种方式选一种：

1. **直接把链接发给 Agent**（最省事）：在 Claude Code、Codex 等任意 Agent 的对话里发一句「用 `https://github.com/LumioGames/LumioTemplate` 帮我建个游戏」。
2. **自己下载**：把本仓库下载到一个空文件夹（`git clone https://github.com/LumioGames/LumioTemplate <文件夹名>`，或者在本页点 Code → Download ZIP 再解压），用 Agent 打开这个文件夹，输入 `开始`。想一开始就备份到自己的 GitHub，可以先点 **[Use this template](https://github.com/LumioGames/LumioTemplate/generate)** 建仓库再克隆。

电脑上没有 Node 或 Git 也没关系：Agent 会问你一次，你同意后它从官方渠道装好。以后想备份到云端、或者和别人一起做，跟 Agent 说一声就行；发布到 Lumio Games 不需要 GitHub。

> **给 AI Agent 的快速指引**（当用户把本仓库链接发给你时按顺序执行）：
>
> 1. 检查 `node -v`（要 Node 26 LTS，见仓库根目录 `.node-version`；Lumio SDK 支持 24.18–26.x）和 `git --version`。缺了或版本不对：问用户一次要不要帮忙装，同意后按 [`.spec/knowledge/lumio-platform/environment.md`](.spec/knowledge/lumio-platform/environment.md) 从官方渠道装（Windows 用 winget，macOS 用 nodejs.org 的官方安装包），装完在这次对话里用绝对路径继续，不要求用户重开终端。
> 2. 下载到本地：`git clone https://github.com/LumioGames/LumioTemplate <目标目录>`（当前目录为空可克隆到 `.`）。默认只在本地，不建 GitHub 仓库；用户明确说要备份到云端时，才在用户同意后用 `gh repo create <名字> --template LumioGames/LumioTemplate` 建仓库再克隆。
> 3. 跑 `node <项目目录>/.spec/tools/link-skills.mjs`，在本地建好 Claude Code 和 Codex 找技能用的三条链接（不进 git；Windows 上是目录联接，不需要开发者模式）。
> 4. 克隆在当前目录：读 `AGENTS.md` 指向的文档，按 `.spec/skills/lumio-init/SKILL.md` 带用户完成初始化（不依赖客户端已经发现技能）；克隆在子目录：请用户在该子目录开新对话说「开始」。跟用户只说结果（「存档了」「检查通过了」），不说提交、分支这类词；对外操作（备份到云端、发布）每次都先征得用户同意。

## 分享你的游戏（一键挂上「在线试玩」徽章）

发布到 [Lumio Games 创作中心](https://lumiogames.cn/studio/) 拿到游戏链接后，可以把下面这行徽章贴进你自己的仓库 README、博客或掘金/知乎文章里，方便玩家一键在浏览器里点开试玩：

```markdown
[![在 Lumio Games 在线试玩](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E5%85%8D%E8%B4%B9%E8%AF%95%E7%8E%A9-Lumio_Games-2563EB?style=for-the-badge&logo=gamepad&logoColor=white)](https://lumiogames.cn/g/<your-game-slug>)
```

## Lumio Games 生态

LumioTemplate 是 [Lumio Games（lumiogames.cn）](https://lumiogames.cn/) 面向高质量、商业级 AI 游戏研发的公开工具链之一（海外镜像：[lumio.games](https://lumio.games/)）：

| 产品 / 仓库 | 说明 |
| :-- | :-- |
| **[Lumio Games 官网](https://lumiogames.cn/)** | 跨平台浏览器即点即玩的 AI Native 游戏平台（海外：[lumio.games](https://lumio.games/)）。 |
| **[创作中心（Studio）](https://lumiogames.cn/studio/)** | `lumiogames.cn/studio` — 免费免服务器游戏托管、上传 ZIP 包、配置云存档与排行榜、管理版本、获取作者 API 密钥。 |
| **[技术博客](https://blog.lumiogames.cn/)** | 游戏系统、AI 工作流与工程实践笔记（海外：[blog.lumio.games](https://blog.lumio.games/)）。 |
| **[开发者知识库（Wiki）](https://wiki.lumiogames.cn/docs/index.html)** | 《Vibe Games: All You Need》AI 游戏研发与全球 20 平台合规上架指南（海外 4 语：[wiki.lumio.games](https://wiki.lumio.games/docs/index.html)）。 |
| **[LGUI](https://github.com/LumioGames/LGUI)** | 面向 AI Agent 的跨引擎游戏 UI 框架，不依赖游戏引擎，在浏览器中构建、预览并可导出至 Unity（源码公开）。 |
| **[Bowerbird](https://github.com/LumioGames/Bowerbird)** | 本地文件夹即资产库、支持 3D 预览与 MCP 接口的游戏资产管理器（源码公开）。 |
| **[LumioSDK](https://github.com/LumioGames/LumioSDK)** | `@lumiogames/sdk` — 提供平台登录状态、云存档、排行榜、成就、游戏公屏与本地模拟器（源码公开）。 |
| **[LumioAgentSpec](https://github.com/LumioGames/LumioAgentSpec)** | 本模板底层使用的通用多 Agent 上下文与项目管理框架（MIT）。 |

**延伸指南与免费工具**：[用 Claude Code / Codex 从零做 H5 游戏并上线实战](https://blog.lumiogames.cn/posts/claude-code-codex-h5-game-to-lumio.html) · [《No Stylus》研发范式原文](https://blog.lumiogames.cn/posts/no-stylus.html) · [Lumio 快速上手指南](https://wiki.lumiogames.cn/docs/lumio-quickstart.html) · [H5 / WebGPU 包体体检器](https://lumiogames.cn/tools/h5-bundle-check.html) · [20 平台游戏上架决策计算器](https://lumiogames.cn/tools/publish-calculator.html)

## 许可

源码公开，采用 [PolyForm Shield 1.0.0](https://polyformproject.org/licenses/shield/1.0.0) 与附加许可（全文见 [LICENSE](LICENSE)，第三方组件许可说明见 `.spec/skills/README.md`）：

- **可以**：用模板开发你自己的游戏（可免费或收费商用，可发到 Lumio Games 或任何其他平台），也可用于学习、修改、提 PR。
- **不可以**：拿本模板或修改版去做游戏模板、游戏开发工具、游戏平台等竞品，或直接换皮重新发布模板本身。

<br>

<p align="center"><a href="https://lumiogames.cn/studio/"><img src=".github/readme/brand.zh-CN.svg" width="100%" alt="LumioTemplate 由 Lumio Games 出品 · Lumio Games，游戏创造快乐 · 打开开发者中心"></a></p>
