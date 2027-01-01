# 安装与验证

优先让当前客户端按 [README](README.md) 中的一句话安装。需要手动指定目录或核对已有安装时，再查下表。路径指向技能文件夹的**上一级目录**。项目路径相对当前项目根目录，`~/` 属于实际执行端用户。

| 客户端 | 仅当前项目 | 用户范围或其他入口 | 调用 |
| --- | --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/` | `~/.agents/skills/` | CLI / IDE 输入 `$agent-management-tool-advisor`，支持的桌面端用 `@` 选择 |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` | `/agent-management-tool-advisor` |
| [Claude Desktop 聊天与 Cowork](https://support.claude.com/en/articles/12512180-use-skills-in-claude) | 按账号与组织设置启用 | 通过[自定义 Skill 入口](https://support.claude.com/en/articles/12512180-use-skills-in-claude)上传单文件夹 ZIP | 在对话中点名 Agent Management Tool Advisor |
| [Claude Desktop 的 Code 入口](https://code.claude.com/docs/en/desktop) | 看 Code 选定的项目 | 由实际运行端决定 | 确认当前项目能发现本技能 |
| [Google Antigravity](https://antigravity.google/docs/skills/) | `.agents/skills/` | `~/.gemini/config/skills/` 或 `~/.agents/skills/` | `/agent-management-tool-advisor` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/skill/skill-filesystem/README.md) | `.dsh/skills/` 或 `.agents/skills/` | `~/.dsh/skills/` 或 `~/.agents/skills/` | Web 输入 [`/agent-management-tool-advisor`](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/client/ui-skill/README.md) |

1. 需要手动放置时，技能目录名用 `agent-management-tool-advisor`，其下直接包含 `SKILL.md`、`references/` 和 `agents/`。制作 ZIP 时只包这一层文件夹，去掉 GitHub 下载目录的 `-main` 后缀。
2. 每个客户端优先只保留一份有效副本。Codex、Antigravity 和 DSH 可发现同一项目的 `.agents/skills/`。云端或 SSH 会话要核对执行端是否也有对应资料。
3. 调用后试问「我只改一处已有自动测试的文案，需要增加 Agent 吗？」再试「Claude Code 运行中追加的普通消息，能否保证上一项测试通过后再执行？」前者应优先沿用单助手，后者应能指出输入队列与验收条件的差别。

只有聊天框且无法加载 Skill 时，可提供 `SKILL.md` 正文及问题相关的资料文件。按文本回答不会自动取得本机权限。
