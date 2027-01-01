<h1 align="center">Agent Management Tool Advisor</h1>

<p align="center">
  <a href="README.md"><img src=".github/badges/zh.svg" alt="简体中文" height="26"></a>
  <a href="README.en.md"><img src=".github/badges/en.svg" alt="English" height="26"></a>
  <a href="https://hits.sh/github.com/Hyzenciaga/agent-management-tool-advisor/" title="Hits.sh"><img src="https://hits.sh/github.com/Hyzenciaga/agent-management-tool-advisor.svg?label=README%20views&amp;color=0f766e" alt="README views" height="26"></a>
</p>

**多订阅、多 Agent、多项目、多台电脑，怎么选适合自己的开发工具？**

Advisor 让你的 Agent 结合当前任务、项目和主力开发环境，先判断现有功能能解决什么。还缺哪一步，再比较工具，或给出一份可以自己实现的开发方案。

- **[5 个开发环境](references/runtime.md)**　比较 Codex、Claude Code、Claude Desktop、Antigravity 和 DeepSeek Harness 的 CLI、Chat、桌面端与 SDK，查清消息什么时候送达、上下文能否保留、谁来审批、结果回到哪里。
- **[25 个工具](references/choices.md)**　按任务查 [Orca](references/tools/orca.md)、[T3 Code](references/tools/t3-code.md)、[Multica](references/tools/multica.md) 等项目。每个工具都列出接入条件、限制和验证办法。
- **[选型方法](references/selection.md)**　先排除不满足硬条件的方案，再比较人工操作、费用和维护成本。一个助手够用时，保留现有做法。

例如，想让另一个助手审代码时，能调用同一款模型、能看到未提交的改动、能把意见送回原来的对话，是三件需要分别确认的事。现成工具做不到时，Advisor 可以给你的 Agent 一份开发方案，列出能复用的接口、需要补写的部分和验收方法。

## 快速开始

把下面这句话发给你正在用的 AI 助手。

```text
请从 https://github.com/Hyzenciaga/agent-management-tool-advisor 为当前客户端安装这个 Skill，优先只装到当前项目，保留已有修改，验证能否调用。如果需要我手动操作，只告诉我下一步。
```

<details>
<summary>也可以用命令安装</summary>

在项目根目录运行，需有 Node.js 和 npm。

```sh
npx skills add Hyzenciaga/agent-management-tool-advisor
```

如果 [Skills CLI](https://github.com/vercel-labs/skills) 提示选择，选当前客户端和项目范围。指定 Claude Code 可在末尾加 `-a claude-code`。其他入口见[安装说明](INSTALL.md)。

</details>

## 试一次

| 你用的工具 | 输入 |
| --- | --- |
| Codex CLI / IDE | `$agent-management-tool-advisor` |
| Claude Code | `/agent-management-tool-advisor` |
| Antigravity / DSH Web | `/agent-management-tool-advisor` |
| Claude Desktop 聊天 / Cowork | 在对话中点名 Agent Management Tool Advisor |

在当前项目中直接调用即可。Advisor 优先使用当前任务、已授权的项目说明与测试入口，以及宿主可用的相关记忆。它不会扫描其他项目、翻私人聊天或自动安装推荐的软件。没有文件权限时可以只给一句脱敏描述。

> 家里的 Mac mini 一直开着，跑着 Codex 和 Claude Code。我出门带笔记本，想连回去看代码、发任务。笔记本合盖后，还想用手机看进度、回复和审批。怎么搭最省事？

默认只给一个建议、理由和验证办法。现有功能够用就停。需要开发计划时再说「把缺的这一步写成我的 Agent 可以实现的任务」。

| 你遇到的情况 | Advisor 会帮你判断 |
| --- | --- |
| [多 Agent](references/selection.md#2-单独判断需要几个执行者) | 分头做省下的时间，够不够抵消传话和复核的成本？ |
| [多订阅](references/choices.md#多订阅与计费) | 想用的工具能不能接上已经付费的订阅？ |
| [多项目](references/choices.md#多项目与工作台) | 能不能不挨个打开窗口，就看出哪个任务在等你回复？ |
| [多台电脑与手机远控](references/remote-access.md) | 任务一直在家里的主机上跑，出门怎么用笔记本远程开发、用手机看进度和审批？ |

## 已整理的开发环境和工具

2027-01-01 核对 · [完整版本与来源](references/versions.md) · [运行方式](references/runtime.md) · [工具对比](references/choices.md)

| 开发环境（ADE） | 参考版本 |
| --- | --- |
| Codex | CLI [v0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0) |
| Antigravity | App [v2.43.1](https://antigravity.google/docs/changelog/) · CLI [v1.6.7](https://antigravity.google/docs/changelog/?tab=cli) |
| Claude Code | [v2.1.358](https://github.com/anthropics/claude-code/releases/tag/v2.1.358) |
| Claude Desktop | [v20.12914.0](https://claude.com/docs/cowork/changelog) |
| DeepSeek Harness | [v0.4.1-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.1-alpha.1) (alpha) |

<details open>
<summary><strong>25 个工具及参考版本</strong></summary>

| 用途 | 工具与版本 |
| --- | --- |
| 项目与工作台 | Orca [v1.4.329](https://github.com/stablyai/orca/releases/tag/v1.4.329) · T3 Code [v0.1.18](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18) · Workmoor [0.1.21](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/apps/desktop/package.json) · Paseo [v0.23.3](https://github.com/getpaseo/paseo/releases/tag/v0.23.3) · Kettu [v0.2.4](https://github.com/KettuAI/Kettu/releases/tag/v0.2.4) |
| 编辑器与终端 | Herdr [0.1.21](https://github.com/herdrdev/herdr-app/blob/c42f0c057fad334580d554fe04acb6085ef35fcd/CHANGELOG.md) · Okena [v0.50.1](https://github.com/contember/okena/releases/tag/v0.50.1) · Alma [0.4.3250](https://github.com/yetone/alma/blob/1cbd573bf4e6d80d50cabf693fad7a95ac470a6a/package.json) · Zed [v1.33.0](https://github.com/zed-industries/zed/releases/tag/v1.33.0) · tmux [3.8b](https://github.com/tmux/tmux/releases/tag/3.8b) · kitty [v0.51.1](https://github.com/kovidgoyal/kitty/releases/tag/v0.51.1) |
| 协作与任务分发 | Multica [v0.19.2](https://github.com/multica-ai/multica/releases/tag/v0.19.2) · Codex Host [v0.71.0](https://github.com/BytePioneer-AI/codex-host/releases/tag/v0.71.0) · Orchbee [v0.1.0-beta.38](https://github.com/i-need-token/orchbee/releases/tag/v0.1.0-beta.38) · Codync [v2.67.0](https://github.com/leepokai/Codync/releases/tag/v2.67.0) · Larkline [v0.10.0](https://github.com/luozhouyang/larkline/releases/tag/v0.10.0) · acpx [v0.28.0](https://github.com/openclaw/acpx/releases/tag/v0.28.0) |
| 助手与入口 | OpenCode [v2.7.0](https://github.com/anomalyco/opencode/releases/tag/v2.7.0) · OpenClaw [v2026.12.26](https://github.com/openclaw/openclaw/releases/tag/v2026.12.26) · Hermes Agent [v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2) · 知了 Desktop AI [v0.20.2](https://github.com/eccstartup/desktop-ai/releases/tag/v0.20.2) |
| 验收、路由与记忆 | RigLock [v0.6.0](https://github.com/Wilson1030/riglock/releases/tag/v0.6.0) · Magpie [v0.1.8189](https://github.com/yetone/magpie/releases/tag/v0.1.8189) · déjà vu [v0.27.1](https://github.com/vshulcz/deja-vu/releases/tag/v0.27.1) · Mnemon [v1.0.1](https://github.com/mnemon-dev/mnemon/releases/tag/v1.0.1) |

</details>

Herdr 取更新日志，Alma 和 Workmoor 取源码中的包版本。版本号供对照，具体功能请看对应资料的核对依据。

[Skill 指令](SKILL.md) · [接入方式对照](references/compatibility.md) · [集成与验收](references/recipes.md) · [安装与调用](INSTALL.md)

## 推荐自己的项目

欢迎作者自荐，也欢迎使用者分享。哪怕只帮一小群人省掉一个步骤，也值得写进来。

1. 按[贡献指南](CONTRIBUTING.md)中的模板添加工具，已有项目可以直接修正对应资料。
2. 写清你和项目的关系、适合谁、什么情况下用不上，附一手资料和一个能复现的小测试。
3. [提交 Pull Request](https://github.com/Hyzenciaga/agent-management-tool-advisor/compare)。请勿上传私有代码、凭证或未经脱敏的聊天记录。

合入后，更新到这一版的用户就能在相关场景中比较你的项目。Advisor 按需求和证据选型，Star 数和作者身份不影响排序。

[MIT 许可证](LICENSE)

<sub>浏览徽章由 Hits.sh 提供，中英文页面共用，从接入后按徽章请求计数，可能受缓存和重复访问影响。</sub>
