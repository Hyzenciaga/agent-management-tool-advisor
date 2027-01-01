# 五种开发环境怎样续接会话、远程操作和加载 Skill

核对日期为 2027 年 1 月 1 日。以下依据官方文档和公开源码整理，未在五种环境里登录试跑。功能还会受版本、账号、管理员设置和项目权限影响。DSH 部分核对到了具体预发布版本。

先按[消息时机和任务流转](runtime.md)区分具体入口。Claude Desktop 的普通对话、Cowork 和 Code 要分别看。

## 先把包放对地方

支持项目目录的客户端，解压后找到直接含有 `SKILL.md` 的 `agent-management-tool-advisor/`，连同配套文件整夹复制。下表的路径都是放它的**上一级目录**。项目路径从项目根目录算起，`~` 指运行工具的用户主目录。每款工具只选一处，避免同名副本混用。

| 工具 | 仅当前项目 | 当前用户的多个项目 | 在交互输入框里点名 |
| --- | --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/` | `~/.agents/skills/` | CLI 或 IDE 输入 `$agent-management-tool-advisor`，ChatGPT 桌面端用 `@` 选择 |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` | `/agent-management-tool-advisor` |
| [Claude Desktop 聊天与 Cowork](https://support.claude.com/en/articles/12512180-use-skills-in-claude) | 在客户端上传技能 ZIP | 按账号和组织设置启用 | 用自然语言点名 Advisor，查看是否调用 |
| [Claude Desktop 的 Code 入口](https://code.claude.com/docs/en/desktop) | 按 Claude Code 所选运行环境查项目 | 以执行端为准 | 核对该会话能否发现技能 |
| [Google Antigravity](https://antigravity.google/docs/skills/) | `.agents/skills/` | `~/.gemini/config/skills/` 或 `~/.agents/skills/` | App 或 CLI 输入 `/agent-management-tool-advisor` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/skill/skill-filesystem/README.md) | `.dsh/skills/` 或 `.agents/skills/` | `~/.dsh/skills/` 或 `~/.agents/skills/` | Web 输入 `/agent-management-tool-advisor` |

例如，在同一个 Git 仓库里，Codex、Antigravity 和 DSH 可共用 `.agents/skills/agent-management-tool-advisor/SKILL.md`。Claude Code 另放一份到 `.claude/skills/agent-management-tool-advisor/SKILL.md`。只给其中一款用时，留意共享目录也会被其他工具发现。

**第一次只做选型。** 试说“根据当前项目和已有偏好，建议我保留或调整哪一步。只问会改变结论的问题。”确认结果引用了正确的工作区；若客户端无法读项目，不能虚构文件依据。

**只有普通聊天框时**，若入口不能读取本机目录，可以上传或粘贴 `SKILL.md` 正文，按需附上它引用的材料，请它只按文字做选型。这样能试问答流程，无法凭这一步取得本机文件、命令或其他会话的权限。

以下命令里的 `ID` 和 `路径` 要换成自己的测试会话标识和目录。CLI 指命令行工具，TUI 指终端里的交互界面。一次执行完就退出的命令适合交给脚本。

## OpenAI Codex

**想在手机上接着看电脑里的任务。** 使用[官方远程连接](https://learn.chatgpt.com/docs/remote-connections)，从在线的 Mac 或 Windows 上运行的 ChatGPT 桌面应用发起配对，两个设备登录同一账号和工作区。单用 Codex CLI 或 [IDE 扩展](https://learn.chatgpt.com/docs/codex/ide) 无法设置手机配对。手机选主机后能续看已有聊天、处理审批，文件和命令仍在主机。普通 ChatGPT 网页聊天有自己的命令菜单。选择 [Codex Cloud](https://developers.openai.com/codex/cloud) 则会进入云端环境。比如电脑上还有一份没推送的改稿，想让手机直接看这份改动，就先核对连的是那台电脑和原来的文件夹。

**想让脚本在同一段对话里追问。** [交互终端](https://learn.chatgpt.com/docs/cli/reference)用 `codex -C "路径"`，恢复用 `codex resume ID`。在可信 Git 仓库内用 [`codex exec --json "任务"`](https://learn.chatgpt.com/docs/non-interactive-mode) 跑单次任务，默认只读。记下 `thread.started` 的 `thread_id`，下一次用 `codex exec resume ID "追问"`。恢复会沿用原工作目录、工作区和沙箱权限。想向既有会话排队发文本，用 `codex queue --thread ID --message "追问"`。加 `--resume` 唤起未加载会话时需运行中的本地后台服务或指定远端服务，恢复失败仍可能退出成功。多个会话重名时，请用完整 ID。如果你需要在不同终端切换正在工作的会话，可用 `codex agents` 查看同一服务上的列表，再核实会话 ID。

**需要分工时**，可明确请 [Codex 子代理](https://learn.chatgpt.com/docs/agent-configuration/subagents)并行检查，CLI 用 `/subagents` 看进度。[导入 Claude Code 或 Cursor](https://learn.chatgpt.com/docs/import) 能带入近期工作。若要让 Claude Code 本身执行任务，还需要单独调用并确认它的授权。开发者可用 [SDK](https://learn.chatgpt.com/docs/codex-sdk) 跑任务，用 [App Server](https://learn.chatgpt.com/docs/app-server) 对已连接的线程发 `turn/steer` 追加当轮输入。Codex 仍可[连接 MCP 工具](https://developers.openai.com/codex/mcp)，旧的 `codex mcp-server` 命令已移除。

**最小检验。** 用 `/skills` 选中本包。在新测试线程里给一个临时编号，等它答完，再用指定 ID 追问编号。核对原线程是否多出这一轮，脚本还要看 `turn.completed` 和实际答案。

## Anthropic Claude Code

**想在终端、编辑器和手机之间切换。** [桌面应用的 Code 标签、VS Code、JetBrains 和网页](https://code.claude.com/docs/en/overview)都有 Claude Code 入口。对本地仓库，在项目目录启动 `claude`，或从桌面端选文件夹。VS Code 与终端共享本地历史。由订阅账号登录时，可在符合条件的终端用 [`/desktop`](https://code.claude.com/docs/en/desktop) 保存会话、转到桌面并结束这次终端交互。想让原任务留在本机运行，在现有会话用 [`/remote-control`](https://code.claude.com/docs/en/remote-control) 接入手机或网页。需要符合条件的订阅和组织权限，单独的 API 密钥不够。给已有[云端任务](https://code.claude.com/docs/en/claude-code-on-the-web)追发消息可用 `claude -p "追问" --cloud ID`，送达后还要等目标会话给出结果。

**先分清哪个进程还在跑。** 已结束的本地对话用 [`claude --resume ID`](https://code.claude.com/docs/en/sessions)，仍在后台跑的用 [`claude attach ID`](https://code.claude.com/docs/en/cli-reference)。同时开两个进程写同一会话，可能丢失部分记录。[单次任务](https://code.claude.com/docs/en/headless)用 `claude -p "任务" --output-format json`。只在可信目录运行，默认会发现项目里的钩子、Skill 和 MCP 配置。`--bare` 会跳过常规 Skill 发现。按需批准工具，程序也可通过 Agent SDK 处理授权。

**想让另一个助手复核。** [子代理](https://code.claude.com/docs/en/sub-agents)在当前任务内分工。需要并行时看[后台子代理](https://code.claude.com/docs/en/sub-agents#run-subagents-in-foreground-or-background)，先核两个目录能否分别读写、授权请求回到哪里、子任务是否能独立验收。如果共享文件或前后依赖尚未解开，保留单助手分步执行。若另一个 Claude 会话已经开着，新版可用 [`@会话名`](https://code.claude.com/docs/en/cross-session-messaging) 指定收件方传文字，对方按自己的权限处理。可先用 `/peers` 查是否具备这项能力。它与默认关闭的实验性 [Agent Teams](https://code.claude.com/docs/en/agent-teams) 分属两项功能。跨厂商可以另装 [OpenAI 官方插件](https://github.com/openai/codex-plugin-cc)，用 `/codex:review` 调本机已授权的 Codex 做只读评审，`/codex:transfer` 会建立可继续的 Codex 线程。反向对接时，[`claude mcp serve`](https://code.claude.com/docs/en/mcp) 只提供工具，逐次确认由调用端负责。

**最小检验。** 在交互终端选 `/agent-management-tool-advisor`，用 `/status` 记下测试会话 ID。退出后按 ID 恢复，核对上轮追问是否保留。若目标是手机接手，先验证回复能否回到原终端。若要求真正审批，在隔离测试目录让原终端发起两次无害的确认请求。第一次手机拒绝，核对没有执行。第二次手机同意，核对只执行了一次。收到推送、显示对话或仅能回复文字都不足以证明能批这项操作。

## Claude Desktop

**安装。** [自定义技能](https://support.claude.com/en/articles/12512180-use-skills-in-claude)需要启用代码执行及文件创建，组织可限制功能。下载本仓库后先解压，去掉目录名末尾的 `-main`。将包含 `SKILL.md`、`references/` 和 `agents/` 的单个 `agent-management-tool-advisor/` 文件夹压成 ZIP，避免双层嵌套。已有单文件夹版 ZIP 可以直接使用。进入 Plugins → Add → Upload plugin，这条路径按官方自定义 Skill 指引上传技能文件夹 ZIP，不需要为此编写插件清单。旧界面走 Customize → Skills → + → Create skill → Upload a skill。确认出现在个人列表中并启用。安装在终端项目中的技能不会因此自动出现在聊天中。

**执行入口。** 聊天与 Cowork 按[账号界面](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude)选择。使用明确授予的文件夹或项目资料，不能把聊天中提及的路径当作读取权限。做开发任务时查看 [Code 桌面应用](https://code.claude.com/docs/en/desktop)所选运行主机和项目。若在远程环境，先确认那一侧能读到项目级 Skill。CLI 与桌面交接另见上节。

**最小检验。** 先用自然语言点名 Advisor，要求只按当前项目推荐。若只有聊天权限，给一段脱敏说明；若已连接测试目录，让它指出一条 README 中的验收规则。对方能说出规则，只证明本次能读材料。若要控制电脑上的另一条会话，按[流转核验](runtime.md)另测。

## Google Antigravity

**想从 IDE 换到终端。** [桌面 App、独立 IDE、编辑器扩展、网页、移动端和 CLI](https://antigravity.google/docs/features/) 各有入口。App 的 Project 可组合多个目录，交互终端从目标目录运行 `agy`，也可用 `--project` 指定项目。终端用 [`/resume`](https://antigravity.google/docs/cli/commands/resume/) 选历史，或用 `agy --conversation ID`。注意选择器的 Other 标签。导入桌面 App 的对话会复制历史、上下文和工具轨迹，请把导入后的终端对话当作副本。要让终端工作断开后继续跑，可用 [`agy agentview`](https://antigravity.google/docs/cli/agent-view/) 的共享服务，`/detach` 后再连。

**想直接接着操作原对话。** [Remote Control](https://antigravity.google/docs/remote-control/) 能从手机或浏览器操控已启用的本地 App 和 CLI，需同一 Google 账号且符合组织策略。已有交互终端可用 `/remote-control` 开启连接，这种连接会随原终端实例退出而结束。[Remote Agents](https://antigravity.google/docs/remote-agents/) 则在 Google 管理的环境运行。云端要用本包，可以从 Plugins → Skills 上传个人 Skill，或让关联的 GitHub 仓库包含项目 Skill。只装在本机的文件不会随云任务过去。

**想写程序调它。** 完成交互登录后，用 [`agy -p "任务" --output-format json`](https://antigravity.google/docs/cli/headless/) 取 `conversation_id`，再加 `--conversation ID` 续问。需要审批却拿不到批准时，动作可能被拒，程序仍返回 0，要检查标准错误和结果。内置[子代理](https://antigravity.google/docs/subagents/)可并行工作，各有自己的上下文，继承父任务的目录权限和沙箱设置。需要让多个执行者和复核者在同一块留言板上协作时，可用 `/swarm`。MCP 可接外部工具，[Python SDK](https://antigravity.google/docs/sdk/overview/) 可嵌入代理逻辑。外部编辑器通过 [`agy acp`](https://antigravity.google/docs/ide/extensions/acp/) 启动的是 Antigravity 代理。这里由编辑器调用 Antigravity，不代表 Antigravity 也能反过来指挥另一款应用。该接口可读取 CLI 历史，直接加载 App 或独立 IDE 的会话 ID 会报 `-32002`。

**最小检验。** App 里点开 `/agent-management-tool-advisor` 的标签核对路径，终端用 `/skills reload` 刷新。测试远程接手时，在手机上补一条编号，让原电脑窗口显示同一条新增消息。

## DeepSeek Harness（DSH）

**先认准入口。** [DeepSeek Harness](https://www.deepseek.com/en/harness/) 有桌面应用和 `dsh web` 启动的本机网页。在 [Web 界面](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/docs/user/guide/index.md)选工作区和主目录，再建会话。可以把 [DeepSeek 网页聊天](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/docs/user/guide/deepseek-chat-import.md)导入为工作区中的 DSH 会话。之后在 DSH 追问时，先看清自己打开的是导入记录还是网站原对话。想从另一台设备访问同一主机，Web 版有[浏览器配对](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/client/remote-connection/README.md)，先确认网络可达。桌面窗口没有这个设置面板。

**终端要看运行配置。** 核对的 [v0.4.1-alpha.1 预发布版](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.1-alpha.1)中，[启动器文档](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/apps/cli/README.md)的 `tui` 例子假定已另装，[内置配置清单](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/util/official-bundles/src/bundles.ts)没有它。单次执行用 [`dsh headless --json "任务"`](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/bundle/headless/README.md)，从开头的 `session` 事件取 `sessionId`，在原目录加 `--session-id ID` 续问。默认的 headless 配置不读取图形端保存的登录和密钥，工具被拒后也可能退出成功。要在开发环境里对接，程序可选 [Python SDK](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/docs/user/guide/python-sdk.md) 或 [`dsh acp`](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/acp/acp/README.md) 自动化接口，后者供程序驱动，支持续会话和挂接 MCP 服务。选 IDE 时要另查编辑器是否能对接这个接口，以及由谁处理授权提示。

**想把一项工作交给另一家。** Web 或桌面的 Plugins 可按需安装官方 [Codex](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/subagent/subagent-codex/README.md) 和 [Claude Code](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/subagent/subagent-claude-code/README.md) 子代理。前者用 Codex App Server，后者用 Claude Agent SDK。各用原产品授权，在父任务的工作目录开一次性新会话，回传最终答复或错误。默认都不会等人在旁边点批准。想请它接着上一轮继续改，就要在任务中写清先前结论、文件名和验收要求。两次会话虽各自独立，同一工作目录里的文件仍可能被改动。还可单独配置 [ACP 子进程](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/subagent/subagent-acp/README.md)。给已有 DSH 会话传话是另一项能力，Web 的 [`session_send_message`](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/docs/user/session-control.md) 默认关闭，回执只证明入箱。启用它会允许给当前工作区之外的普通会话发消息，先确认需要这个范围。

**最小检验。** 在 Web 输入 [`/agent-management-tool-advisor`](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/client/ui-skill/README.md)，展开 Instructions 核对加载内容。若测试脚本续问，检查同一 ID 的第二轮答案、`tool_result.error.code` 和实际文件变化。

## 怎么判断自己还缺什么

在没有敏感材料的测试项目里，给第一轮一个只出现在对话里的随机编号。第二个入口别再写编号，只追问“上一轮的编号是什么”。答对说明它得到了部分上下文。再从第二个入口追加一条新消息，看原窗口是否也收到，核对目标主机、项目路径和会话 ID。只有旧历史相同，仍可能是导入的副本。要验证无人值守任务，还得检查工具有没有被拒、产物是否真的出现。
