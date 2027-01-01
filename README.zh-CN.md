# Agent Management Tool Advisor

[![English](.github/badges/en.svg)](README.md) [![简体中文](.github/badges/zh.svg)](README.zh-CN.md)

**根据你的订阅、项目和设备，帮你选合适的 Agent 管理工具。**

你订阅了哪些 AI 服务？几个 Agent 怎么分工、同时跑多少个项目？离开工位后，要从哪台设备接手哪台电脑上的任务？Agent Management Tool Advisor 会结合这些需求，对比 [Orca](https://github.com/stablyai/orca)、[T3 Code](https://github.com/pingdotgg/t3code)、[Multica](https://github.com/multica-ai/multica) 等项目，推荐适合你的方案，说明取舍，并给出一个能用实际任务验证的办法。

如果现有工具就够用，Advisor 会告诉你怎么配。需要自己做工具时，它会给你的编程 Agent 一份开发方案，列出能复用的功能、要对接的接口、需要补写的部分和验收方法。

## 快速开始

下面两种安装方式任选一种。

### 1. 命令安装

电脑上需要有 Node.js 和 npm。在项目根目录运行下面这条命令。

```sh
npx skills add Hyzenciaga/agent-management-tool-advisor
```

如果 [Skills CLI](https://github.com/vercel-labs/skills) 弹出选择菜单，选你正在用的编程助手和当前项目范围。想明确指定 Claude Code，可以在命令末尾加上 `-a claude-code`。装好后按下文核对目录。

### 2. 让 AI 帮你安装

把这句话发给能访问 GitHub、能写入当前项目的编程助手。

```text
请从 https://github.com/Hyzenciaga/agent-management-tool-advisor 安装这个 Skill，只装到当前项目里你能识别的技能目录，保留已有的本地修改，装好后检查 SKILL.md 和 references/ 是否齐全，并告诉我怎么调用。
```

## 试一次

| 你用的工具 | 输入 |
| --- | --- |
| Codex CLI / IDE | `$agent-management-tool-advisor` |
| Claude Code | `/agent-management-tool-advisor` |
| Antigravity / DSH Web | `/agent-management-tool-advisor` |

调用后，说说你上次遇到的麻烦和限制。

> 我用 Claude Code，午饭时偶尔想用手机批准电脑上正在跑的任务。电脑能一直在线。能用原来的工具解决吗？给我一个能验证的办法。

Advisor 可以直接建议你**继续用现有工具**。它只做分析，不会自动安装推荐的软件或启动其他助手。

| 你遇到的情况 | Advisor 会帮你判断 |
| --- | --- |
| 多 Agent | 分头做省下的时间，够不够抵消传话和复核的成本？ |
| 多订阅 | 想用的工具能不能接上已经付费的订阅？ |
| 多项目 | 能不能不挨个打开窗口，就看出哪个任务在等你回复？ |
| 多台电脑 | 换一台设备后，能不能接手原来正在跑的任务？ |

### 确认安装位置

Codex、Antigravity 和 DSH Web 查项目里的 `.agents/skills/`，Claude Code 查 `.claude/skills/`。打开里面的 `agent-management-tool-advisor/`，确认能看到 `SKILL.md` 和 `references/`。手动安装也可以[下载仓库](https://github.com/Hyzenciaga/agent-management-tool-advisor/archive/refs/heads/main.zip)，解压后去掉文件夹名末尾的 `-main`，再把整个文件夹放进对应目录。

[选型规则](SKILL.md) · [各工具的安装位置和版本限制](references/native.md) · [候选项目对比](references/choices.md)

[agents/openai.yaml](agents/openai.yaml) 是 OpenAI 客户端的可选配置，用来显示名称、短简介和默认提示词。各端共用的选型规则在 [SKILL.md](SKILL.md)。

## 推荐自己的项目

欢迎作者自荐，也欢迎使用者分享。哪怕只帮一小群人省掉一个步骤，也值得写进来。

1. 打开 [community.md](references/community.md)，复制模板，在「已收录项目」下添加你的条目。修正已有项目可以直接编辑原条目。
2. 写清你和项目的关系、适合谁、什么情况下用不上，附一手资料和一个能复现的小测试。
3. [提交 Pull Request](https://github.com/Hyzenciaga/agent-management-tool-advisor/compare)。请勿上传私有代码、凭证或未经脱敏的聊天记录。

合入后，更新到这一版的用户就能在相关场景中比较你的项目。Advisor 按需求和证据选型，Star 数和作者身份不影响排序。

[MIT 许可证](LICENSE)
