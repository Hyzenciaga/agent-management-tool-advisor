# Claude Code

参考版本 [v2.1.358](https://github.com/anthropics/claude-code/releases/tag/v2.1.358)。[终端、编辑器、桌面 Code 和云端](https://code.claude.com/docs/en/overview)有不同的运行位置。普通聊天和 Cowork 见 [Claude Desktop](claude-desktop.md)。

## 入口与运行位置

| 目标 | 入口和条件 | 保留的状态 |
| --- | --- | --- |
| 恢复本地记录 | [`claude --resume ID`](https://code.claude.com/docs/en/sessions)，在原目录继续最近一条才用 `--continue` | 以会话 ID 和工作目录消除歧义。要保留原会话分支时另查分叉 |
| 打开活跃后台任务 | [`claude attach ID`](https://code.claude.com/docs/en/cli-reference)。自 v2.1.285 起，支持的交互入口用 `--resume` 选中活跃后台会话时也可自动接入 | 保留后台进程。禁用 Agent View、非交互参数或旧版可能改变行为。不要另起两个写入进程 |
| 从手机或网页控制本机任务 | 已有终端启用 [`/remote-control`](https://code.claude.com/docs/en/remote-control)。核对可用订阅、组织策略与在线主机，仅有 API key 不够 | 本地继续执行。手机能看见对话后，还需验证目标操作能否批准或拒绝 |
| 从终端转桌面 | [`/desktop`](https://code.claude.com/docs/en/desktop) 按登录方式处理 | 订阅登录会保存会话、在桌面打开并结束终端交互。Console 或 API key 登录可出现复制会话或新建等选项 |
| 云端执行 | [`claude --cloud "任务"`](https://code.claude.com/docs/en/claude-code-on-the-web) 新建云任务，`claude -p "追问" --cloud ID` 向已有云会话排队 | 云端有自己的文件环境。CLI 创建云任务不会把当前活跃本地进程搬过去 |

### 从外面操作常开主机

[Remote Control](https://code.claude.com/docs/en/remote-control) 让主机继续使用本地项目、工具和配置。笔记本浏览器用 claude.ai/code，手机用 Claude 应用的 Code 入口。两端可查看同一会话进度并追问。根据需求区分两种主机端操作。

- 只控制已经运行的终端任务，在对应会话用 `/remote-control`，保留原进程。
- 还要从外面新建任务，在主机目标目录运行并保留 `claude remote-control` 服务，或通过桌面 Code 开放指定文件夹并允许新建会话。远端选这台主机及目录。

若使用自定义模型网关、第三方云平台端点或只有 API 密钥，先核实原生远控限制。缺少原生路径时，按[远程访问](../remote-access.md)评估已获准的终端方案。不要为远控擅自更换登录或网关。

## 账号与用量

用 [`/usage`](https://code.claude.com/docs/en/commands) 查看会话成本、套餐限额和活动统计。支持的订阅可查看用量构成。登录方式与账单以[实际账号](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan)为准。同一订阅下 Claude Code 和桌面聊天[共享使用限额](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work)，不能把两个入口显示的剩余量相加。

## 消息与上下文

- [交互终端队列](https://code.claude.com/docs/en/interactive-mode#queue-messages-while-claude-works)。忙时 Enter 先排队。普通消息可在工具调用完成后于当轮送达。仍在队列的消息按输入顺序送出。可排队的命令和 `!` 形式的 shell 命令等整轮结束后逐项执行。部分命令如 `/status` 立即执行。Ctrl+Enter 可提前发送。严格依赖 A 成功的 B 应由结果检查触发。
- [子代理](https://code.claude.com/docs/en/sub-agents)适合当前任务内的独立检查，[后台运行](https://code.claude.com/docs/en/sub-agents#run-subagents-in-foreground-or-background)需核对所需权限。给现有会话传文字用 [`@会话名`](https://code.claude.com/docs/en/cross-session-messaging)，先用 `/peers` 检查可达性。对方使用自己的上下文和授权。[Agent Teams](https://code.claude.com/docs/en/agent-teams) 是另一项默认关闭的实验功能。
- 需要 Codex 独立复核时，[OpenAI 官方插件](https://github.com/openai/codex-plugin-cc)的 `/codex:review` 可向本机已授权的 Codex 发起评审。带具体质疑用 `/codex:adversarial-review`。`/codex:transfer` 建立可继续的 Codex 线程。一次性检查也可以只交付指定版本的脱敏差异。

## 接口、状态与审批

- [`claude -p "任务" --output-format json`](https://code.claude.com/docs/en/headless) 可执行单次任务。按实际工作目录核对钩子、Skill 和 MCP 配置。`--bare` 会跳过常规 Skill 发现。[`claude mcp serve`](https://code.claude.com/docs/en/mcp)向调用端提供工具，调用端负责逐次确认。
- [Agent SDK](https://code.claude.com/docs/en/agent-sdk/sessions) 应保存 `session_id`，显式选择恢复或分叉。按[执行循环](https://code.claude.com/docs/en/agent-sdk/agent-loop)读取 `ResultMessage.subtype` 和 `is_error`，识别错误和用量上限，另查目标文件与测试。工具授权和独立审核须分别记录。

## 验证

在测试会话运行期间各排入一条普通消息和一条无害命令，核对交付轮次。若业务约束为“测试失败就不能执行 B”，故意让 A 失败并确认 B 没有启动。远程审批则测试拒绝后原主机没有执行。
