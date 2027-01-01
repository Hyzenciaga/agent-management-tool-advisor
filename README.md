# Agent Management Tool Advisor

用一次真实任务，判断要不要多开一个助手、换个工具，或者把两个现有工具接起来。

比如你有六个项目，常常回错窗口。先试着把仓库名放到窗口标题最前面。两条消息同时等回复时，如果一眼就能选对，选型到这里就结束了。

如果现有办法还差一步，Advisor 会查 Codex、Claude Code、Antigravity 或 DeepSeek Harness 的原生能力，再从[候选项目](references/choices.md)和[社区贡献](references/community.md)里找合适的做法，给出取舍和一个小测试。只做分析，不自动装软件或启动其他助手。

## 怎么用

下载仓库并解压，把含有 `SKILL.md` 的目录改名为 `agent-management-tool-advisor`，连同 `agents` 和 `references` 放到下表对应的项目目录。也可以直接克隆到对应位置。

| 使用入口 | 放置目录 | 调用 |
| --- | --- | --- |
| Codex CLI 或 IDE | `.agents/skills/` | `$agent-management-tool-advisor` |
| Claude Code | `.claude/skills/` | `/agent-management-tool-advisor` |
| Antigravity、DSH Web | `.agents/skills/` | `/agent-management-tool-advisor` |

例如 Codex 的入口文件是 `.agents/skills/agent-management-tool-advisor/SKILL.md`。其他安装位置和版本限制见[原生入口说明](references/native.md)。

调用后，试着描述刚遇到的麻烦。

> 我用 Claude Code，午饭时偶尔想用手机批准电脑上正在跑的任务。电脑能一直在线。能用原来的工具解决吗？给我一个能验证的办法。

## 推荐自己的项目

欢迎作者自荐，也欢迎使用者分享。哪怕只帮一小群人省掉一个步骤，也值得写进来。

1. 打开 [references/community.md](references/community.md)，复制模板，在「已收录项目」下添加你的条目。
2. 写明适用场景、局限、你和项目的关系，附一手资料和一个别人能复现的例子。
3. 在 GitHub 提交 Pull Request。修正已有项目也可以直接改对应的资料页。

合入后，更新到这一版的用户就能在相关场景中比较你的项目。Advisor 按需求和证据选型，Star 数和作者身份不影响排序。请勿提交私有代码、凭证或未脱敏的聊天记录。

[查看选型规则](SKILL.md) · [查看许可证](LICENSE)
