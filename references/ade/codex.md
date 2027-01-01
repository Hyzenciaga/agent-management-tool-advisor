# Codex

参考版本为 CLI [v0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0)。桌面端、IDE、移动端和 SDK 另按各自文档判断。[版本索引](../versions.md)

## 入口与运行位置

| 入口 | 任务在哪里运行 | 接手条件 |
| --- | --- | --- |
| [CLI](https://learn.chatgpt.com/docs/cli/reference) / [IDE](https://learn.chatgpt.com/docs/codex/ide) | 使用所选目录或所连服务 | CLI 可用 `codex -C "目录"` 启动，`codex agents` 找同一服务上的会话，`codex resume ID` 恢复指定历史。重名时使用完整 UUID |
| [ChatGPT 桌面端与手机](https://learn.chatgpt.com/docs/remote-connections) | 本地文件和命令留在所选主机，桌面还可连接 SSH 项目 | 手机配对从在线、保持唤醒的 Mac 或 Windows 桌面应用发起。需同一账号和工作区，仅装 CLI 或 IDE 无法完成该配对 |
| [Codex Cloud](https://developers.openai.com/codex/cloud) | 独立云端环境 | 确认云端拿到所需仓库版本、依赖与授权。本机未提交改动的可见性须单独验证 |

### 家中主机与两个远程客户端

让 Mac mini 上的 ChatGPT 桌面应用保持在线，在这台机器准备项目、工具、登录和 MCP 服务。按[远程连接说明](https://learn.chatgpt.com/docs/remote-connections)，笔记本若有 Settings → Connections → Control other devices，可添加 Mac mini。手机在 ChatGPT 的 Codex 或 Remote 中选同一主机，可看差异和测试结果、发起任务、补充指令、处理批准请求与接收提醒。

电脑控制另一台电脑的入口分批开放。若用 SSH 连接开发环境，核对手机实际连接的桌面主机。若手机通过外出笔记本再访问 Mac mini，合盖后这条路径可能断开。只有终端入口时，另看[远程终端和工作台](../remote-access.md)。

## 账号与用量

在活动 CLI 中用 [`/status`](https://learn.chatgpt.com/docs/developer-commands?surface=cli) 核对当前模型、权限和会话用量。订阅额度、重置时间及可用点数看 [ChatGPT 设置 → Usage](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)。使用 [API key 登录](https://learn.chatgpt.com/docs/auth) 的调用按对应 API 账号计费。比较订阅前先确认当前认证方式和工作区。

## 消息与上下文

- [交互输入](https://learn.chatgpt.com/docs/prompting)。运行中，CLI 的 Enter 引导当前轮，Tab 排到下一轮。桌面端 Steer 和 Queue 对应这两种动作，默认行为取决于 Follow-up behavior。待发消息可重排。顺序依赖测试结果时应先检查测试，再发下一步。
- [向指定线程排队](https://learn.chatgpt.com/docs/cli/reference)。`codex queue --thread ID --message "内容"` 只发文本。加 `--resume` 可尝试恢复未加载线程，需本地后台服务或指定远端。恢复失败可能只给警告仍返回成功，需查目标线程是否实际开始新一轮。
- [非交互执行](https://learn.chatgpt.com/docs/non-interactive-mode)。`codex exec --json "任务"` 默认只读。保存 `thread.started` 中的 `thread_id`，用 `codex exec resume ID "追问"` 续问，复查原目录、工作区与沙箱权限。[导入其他工具的历史](https://learn.chatgpt.com/docs/import)只提供上下文，不能据此认定外部客户端仍在执行。
- [内置子代理](https://learn.chatgpt.com/docs/agent-configuration/subagents)可做独立分工，CLI 通过 `/subagents` 查进度。若要求另一家执行审查，需另证目标执行器、授权和结果回传。

## 接口、状态与审批

- 固定顺序的任务用 [Codex SDK](https://learn.chatgpt.com/docs/codex-sdk) 同一线程重复 `run`，进程重启后用 `resumeThread`。需要响应活跃任务时用 [App Server](https://learn.chatgpt.com/docs/app-server)。`thread/status/changed` 反映线程状态，`turn/started` 标识本轮。发 `turn/steer` 必须匹配 `expectedTurnId`。轮次变化就停止旧操作。
- 受理返回的 ID 只用于关联。处理审批请求时核实动作、目录与范围，收到 `turn/completed` 后看最终状态和产物。取消也会产生结束事件。CLI JSON 事件与 App Server 方法名不能混用。[MCP 客户端](https://developers.openai.com/codex/mcp)用于接工具，不能由此推断外部应用能写回原线程。

## 验证

远程审批用同一主机下两个测试线程，只让其中一个请求无害操作。手机拒绝后原目录应无变化，另一次允许后只执行一次。脚本排队则核对原线程新增的轮次、结果状态和产物。两项测试分别验收。
