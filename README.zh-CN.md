# Agent Management Tool Advisor

[![English](.github/badges/en.svg)](README.md) [![简体中文](.github/badges/zh.svg)](README.zh-CN.md)

**让你的 Agent 结合当前项目和主力开发环境，判断用现成功能、选管理工具，还是自己搭。**

Advisor 内置两份调研。你的 Agent 可以直接对照，通常只需补查与你的版本或权限有关的差异。

- **[开发环境与接口](references/runtime.md)**　比较 Codex、Antigravity、Claude Code、Claude Desktop 和 DeepSeek Harness。区分 CLI、聊天、桌面与 SDK，说明忙时消息何时送达、哪些上下文会保留、谁在等批准，以及结果怎么回到原任务。
- **[管理工具与开源项目](references/choices.md)**　以 [Orca](https://github.com/stablyai/orca) 为参照，整理 [T3 Code](https://github.com/pingdotgg/t3code)、[Multica](https://github.com/multica-ai/multica) 等 24 个项目的适用场景、接入条件与局限。

例如，想让另一个助手审代码时，能调用同一款模型、能看到未提交的改动、能把意见送回原来的对话，是三件需要分别确认的事。现成工具做不到时，Advisor 可以给你的 Agent 一份开发方案，列出能复用的接口、需要补写的部分和验收方法。

> 根据当前项目和你已有的相关记忆，帮我选最合适的做法。只问会改变结论的问题。

## 快速开始

支持项目目录的编程助手，下面两种方式任选一种。Claude Desktop 聊天和 Cowork 请直接看[桌面端安装](#claude-desktop)。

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

### Claude Desktop

**聊天和 Cowork**　[下载仓库](https://github.com/Hyzenciaga/agent-management-tool-advisor/archive/refs/heads/main.zip)，解压后去掉文件夹名称末尾的 `-main`。将含 `SKILL.md`、`references/` 和 `agents/` 的整个文件夹压成 ZIP。按[官方说明](https://support.claude.com/en/articles/12512180-use-skills-in-claude)在 Plugins → Add → Upload plugin 上传并启用。旧界面走 Customize → Skills。需启用代码执行与文件创建，组织设置可能限制使用。

**Code 入口**　按 Claude Code 的项目方式安装，确认技能在实际执行任务的机器和目录里可见。上传聊天技能不会替你授权本地文件夹。

## 试一次

| 你用的工具 | 输入 |
| --- | --- |
| Codex CLI / IDE | `$agent-management-tool-advisor` |
| Claude Code | `/agent-management-tool-advisor` |
| Antigravity / DSH Web | `/agent-management-tool-advisor` |
| Claude Desktop 聊天 / Cowork | 在对话中点名 Agent Management Tool Advisor |

在当前项目中直接调用即可。Advisor 优先使用当前任务、已授权的项目说明与测试入口，以及宿主可用的相关记忆。它不会扫描其他项目、翻私人聊天或自动安装推荐的软件。没有文件权限时可以只给一句脱敏描述。

> 我主要用 Claude Code，午饭时想用手机批准正在跑的任务，电脑会一直开着。

默认只给一个建议、理由和验证办法。现有功能够用就停。需要开发计划时再说「把缺的这一步写成我的 Agent 可以实现的任务」。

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
