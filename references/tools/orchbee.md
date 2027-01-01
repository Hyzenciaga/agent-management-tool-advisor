# Orchbee

[项目主页](https://github.com/i-need-token/orchbee) · 参考版本 [v0.1.0-beta.38](https://github.com/i-need-token/orchbee/releases/tag/v0.1.0-beta.38)（测试版） · [源码 408fc749](https://github.com/i-need-token/orchbee/tree/408fc74950269f2ef0415a4bb7097776cc520dfd) · [版本索引](../versions.md)

**适用需求**　保留多个原生终端，用句柄为运行中的 Agent 追加消息，或从桌面和终端接回同一后台会话。

**接入与运行**　[桌面、TUI 与 CLI](https://github.com/i-need-token/orchbee/blob/408fc74950269f2ef0415a4bb7097776cc520dfd/README.zh-CN.md#L27-L58)共用后台。可启动 Codex、Claude Code、Antigravity CLI。带差异与审批的 Chat 切换目前只明确核到 Antigravity CLI。[SSH 跨机](https://github.com/i-need-token/orchbee/blob/408fc74950269f2ef0415a4bb7097776cc520dfd/README.zh-CN.md#L122-L130)仍依赖在线执行端。

**状态与交接**　[CLI](https://github.com/i-need-token/orchbee/blob/408fc74950269f2ef0415a4bb7097776cc520dfd/apps/orchbee/docs/cli-agent-skill.zh-CN.md#L50-L86) 的 `orchbee agent start` 新建任务，`agent send` 按句柄投递给已有对象。[由代理发起的消息](https://github.com/i-need-token/orchbee/blob/408fc74950269f2ef0415a4bb7097776cc520dfd/apps/orchbee/src/cli/agent_send.rs#L1-L3)携带发件方及回信方式。`agent wait` 对自己启动的上述三种代理可取完整末次回答，其他情况可能只读到屏幕末尾。

**限制与取舍**　[内置识别表](https://github.com/i-need-token/orchbee/tree/408fc74950269f2ef0415a4bb7097776cc520dfd/apps/orchbee-server/resources/agent-detection)未核到 DSH 专用适配。普通终端能启动后仍须检查消息识别和回传。后台终端能重连不保证能恢复已结束的厂商聊天。二开先用 JSON 输出，必要时核对 [agent_wait.rs](https://github.com/i-need-token/orchbee/blob/408fc74950269f2ef0415a4bb7097776cc520dfd/apps/orchbee/src/cli/agent_wait.rs) 和[MIT 许可](https://github.com/i-need-token/orchbee/blob/408fc74950269f2ef0415a4bb7097776cc520dfd/LICENSE)。

**验证方法**　A 启动测试 B，B 就一个缺失字段向 A 追问，A 补齐，B 按原句柄回报并结束。要求答复首尾标记均可读、没有重复发送。超时先查会话状态。
