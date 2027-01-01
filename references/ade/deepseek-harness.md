# DeepSeek Harness（DSH）

参考版本 [v0.4.1-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.1-alpha.1)（预发布）。识别实际使用的 [Harness](https://www.deepseek.com/en/harness/) 入口。只知道用户选了 DeepSeek 模型，无法判定运行环境或授权方式。

## 入口与运行位置

| 入口 | 任务与身份 | 兼容边界 |
| --- | --- | --- |
| 桌面端 / `dsh web` | [工作区和主目录](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/docs/user/guide/index.md)决定文件位置。[导入 DeepSeek 网页聊天](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/docs/user/guide/deepseek-chat-import.md)在 DSH 内生成工作区会话 | 导入后追问落在 DSH。Web 服务支持[浏览器配对](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/client/remote-connection/README.md)访问同一主机，需网络可达和授权。桌面窗口没有同一设置面板 |
| `dsh headless` | 以当前工作目录和 profile 执行，默认不读取图形端持久保存的登录与密钥 | 按[启动器](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/apps/cli/README.md)和[内置配置](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/util/official-bundles/src/bundles.ts)核对已安装的 profile。不能仅凭 `dsh` 可用就推断已有 `tui` 或第三方桥 |
| [Python SDK](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/docs/user/guide/python-sdk.md) / [`dsh acp`](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/acp/acp/README.md) | SDK 管理执行，ACP 供外部客户端驱动，可续会话和接 MCP | 核对编辑器适配、权限提示由谁处理，以及目标会话是否属于同一运行环境 |

需要多端控制时，让获准的主机运行 Web 服务，笔记本和手机分别访问同一服务。按[浏览器配对](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/client/remote-connection/README.md)核对地址可达性与设备授权。配对只建立浏览器访问权限，不能让局域网地址自动在蜂窝网络上可达。后台推送及目标动作审批需另验。

## 账号与用量

在 [Settings → Models](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/docs/user/guide/providers.md) 核对提供方、模型和端点。图形端与 headless 可能使用不同认证配置。剩余额度和费用以实际提供方的账户记录为准。只需识别来源，无需读取密钥。

## 消息与上下文

- Web profile 的 [`session_send_message`](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/docs/user/session-control.md) 默认关闭。启用后可向同一 Harness 进程内其他普通会话发送文本，范围可能跨工作区。忙时在下一次接收输入的机会处理，空闲时开启一轮，未加载的会话先恢复。已归档会话拒收。
- `message_id` 只证明入箱。接收方仍可能取消或退出。发出后即使出现 `ABORTED` 也可能已入箱，先核实再决定是否重试。没有自动完成回执。若要回信，自行关联请求和回复并限制轮数。
- 子代理树内通信另用 `send_message`。普通会话不能用上述跨会话工具回复子代理。[ACP 子进程](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/subagent/subagent-acp/README.md)也需另配，不能凭同一模型名认定会话互通。

## 接口、状态与审批

- [`dsh headless --json "任务"`](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/bundle/headless/README.md) 从起始 `session` 事件取 `sessionId`。在同一目录用 `--session-id ID` 续问，复查目录授权。逐项核 `tool_result.error.code` 及实际产物，工具拒绝仍可能有成功退出码。
- 官方 [Codex 插件](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/subagent/subagent-codex/README.md)调用 App Server，[Claude Code 插件](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/subagent/subagent-claude-code/README.md)调用 Agent SDK。两者分别用原产品授权，在父任务目录开新会话，回传最终结果或错误。默认权限模式分别为 `never` 与 `dontAsk`，不等待人工批准。新会话仍可能更改同一目录，要求只读时要在执行端实际限制写入。
- 需要对接任务看板时，先核对 [Multica 桥的版本范围](../tools/multica.md)。即使通用 ACP 能启动，也需要单独确认专用 profile 是否兼容。

## 验证

对测试任务分别记录入箱 ID、目标会话开始处理的证据、回信和实际产物。模拟缺少目录权限，确认父任务能看到错误且不会继续放行。若用户要求原外部会话接手，插件新建会话不满足该条件。
