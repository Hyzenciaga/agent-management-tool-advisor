# Paseo

[项目主页](https://github.com/getpaseo/paseo) · 参考版本 [v0.23.3](https://github.com/getpaseo/paseo/releases/tag/v0.23.3) · [源码 3488aee0](https://github.com/getpaseo/paseo/tree/3488aee0ed142fb5d231dabfb001b97d7188fdd3) · [版本索引](../versions.md)

**适用需求**　在手机或另一台电脑操作常开主机上的多个 Agent、终端与代码差异，或向该服务中已有的 Agent 发送任务。

**接入与运行**　主机需运行 daemon 并完成工具登录。[远程访问](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/public-docs/server/remote-access.md)中桌面与 CLI 可用 SSH 隧道，手机可走中继或 Tailscale。[提供方](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/public-docs/providers/index.md)分别使用 Codex App Server、Claude Agent SDK 和 `agy acp`。旧记录范围分查 [Codex](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/packages/server/src/server/agent/providers/codex-app-server-agent.ts#L9451-L9526)、[Claude Code](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/packages/server/src/server/agent/providers/claude/agent.ts#L2287-L2303)、[Antigravity CLI](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/public-docs/providers/antigravity.md#L63-L68)。DSH 的[自定义 ACP](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/public-docs/providers/custom.md#L154-L172)仍待适配验证。

**笔记本和手机远控**　在 Mac mini 上保留[后台服务](https://paseo.sh/docs/server/running-the-daemon)。笔记本的桌面或 CLI 可通过 SSH 连接已在运行的 daemon，SSH 连接本身不会启动它。手机独立走 Paseo Relay 或与主机同一 Tailscale 私网，桌面与网页也可使用这两条路径。若希望笔记本关机后手机仍能访问，应把手机配对到主机的 daemon。按[访问权限](https://paseo.sh/docs/server/access-and-permissions)检查设备授权和撤销方式。

**状态与交接**　[编排接口](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/public-docs/orchestration.md)中 `create_agent` 创建的附属子代理默认订阅完成通知。`send_agent_prompt` 给已有 Agent 发消息，要求回信时附发送方 ID。接收方忙时，Agent 发信默认尝试 `steer`，不支持时回退 `queue`。人从 shell 执行 `paseo send` 默认 `interrupt`，可能中止本轮。

[TypeScript SDK](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/public-docs/sdk/index.md#L59-L92) 的 `agents.create` 只确认创建。`waitForFinish()` 返回 `idle`、`permission`、`error` 或 `timeout`。超时后任务可能仍在运行。`idle` 后仍要检查返回内容。

忙时希望排队，用 [MCP 参数](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/public-docs/reference/mcp.md) `activeTurnBehavior: "queue"` 或 [CLI 参数](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/public-docs/reference/cli.md) `paseo send <id> --behavior queue "内容"`。后者通常等待完成，`--no-wait` 只改变等待行为。MCP 投递不会自动订阅已有 Agent。发起 Agent 可用 `subscribe_agent` 订阅后续状态，`get_agent_activity` 或 `paseo logs <id>` 查时间线。状态通知和时间线摘要均不能代替原请求的完整答复。

**限制与取舍**　没有在线主机时无法保留这条执行路径。排队后再次引导可能让前一条消息提前进入当轮，严格串行应检查终态再发送。[外部 HTTP MCP](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/public-docs/mcp.md#L83-L91) 默认关闭。自定义扩展另核[插件权限](https://paseo.sh/docs/plugins)及[Apache-2.0 与第三方声明](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/LICENSE#L1-L8)。编排依据为 [v0.23.2](https://github.com/getpaseo/paseo/blob/v0.23.2/public-docs/orchestration.md)，与版本索引的发布号分开判断。

**验证方法**　在两个空闲测试 Agent 之间传一个请求 ID，核对结果回到指定发起方。再向忙碌的目标排队，核对原轮未中断、下一轮按预期启动、请求方确实收到完整答复。模拟等待授权和超时，确认没有重复发起或误判完成。
