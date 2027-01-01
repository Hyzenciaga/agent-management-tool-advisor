# Workmoor

[项目主页](https://github.com/Dannieeth/workmoor) · 包版本 [0.1.21](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/apps/desktop/package.json) · [源码 40fe2904](https://github.com/Dannieeth/workmoor/tree/40fe29044f83a42d36d5a8a31bd990694b267738) · [版本索引](../versions.md)

**适用需求**　偏好本机桌面工作台、多个工作树与线程，希望自行控制更新，并能承担编译维护。需要成套手机端时改查 [T3 Code](t3-code.md)。

**接入与运行**　[项目说明](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/README.md)列为 T3 Code 的非官方衍生版，独立使用 `~/.t6`。内置终端及 Codex、Claude Code 和 [Antigravity](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/docs/user/providers-antigravity.md) 对话。核对实际执行端的登录。DSH 可查[本地 ACP 配置](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/docs/user/providers-acp.md)。[桌面 SSH](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/docs/user/ssh-machines.md) 要求远端已运行兼容服务，具备代理授权和非交互 SSH 凭据。

**状态与交接**　[扫描器](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/apps/server/src/project/AgentSessionScanner.ts#L94-L103)和[导入器](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/apps/server/src/project/AgentSessionImporter.ts#L263-L290)处理近 30 天活跃的 Claude Code 与 Codex 记录，保留恢复标识。[跨执行器交接](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/docs/user/portable-handoffs.md)默认取最多约 1.6 万 token 的初始上下文，不带附件和原始工具状态。内部用 `delegate_task`，[本地 MCP](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/docs/user/outside-agents.md) 用 `t6_thread_launch`、`t6_thread_wait`。事件订阅有续期要求。

**限制与取舍**　移除了手机端、云中继、账号系统和自动更新。模型调用、版本检查等仍可能联网。完全离线的需求需单独核实。[源码构建](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/docs/user/install.md)的[依赖清单](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/package.json)指定 Node 26.15.1 和 pnpm 12.26.0，需自行跟进上游修复。

**验证方法**　让同一项目里两条会话分别保存不同的测试标记。切换执行器后核对近期信息、附件缺失情况，用 [`t6 thread show <线程ID> --json`](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/apps/server/src/cli/thread.ts#L1390-L1430) 比对来源。确认能接受需要手动维护的版本升级。
