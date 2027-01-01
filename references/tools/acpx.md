# acpx

[项目主页](https://github.com/openclaw/acpx) · 参考版本 [v0.28.0](https://github.com/openclaw/acpx/releases/tag/v0.28.0) · [源码 886320c3](https://github.com/openclaw/acpx/tree/886320c3c43021acb6e31509bdf0f841d56f03f5) · [版本索引](../versions.md)

**适用需求**　需要从同一个脚本向多种编程助手提交任务，区分单次执行、持久会话续问和忙时排队。只调用一家时优先查该厂商的原生 CLI 或 SDK。

**接入与运行**　[CLI](https://github.com/openclaw/acpx/blob/886320c3c43021acb6e31509bdf0f841d56f03f5/docs/CLI.md) 通过 ACP 连接对应适配器。分别核对 [Codex](https://github.com/openclaw/acpx/blob/886320c3c43021acb6e31509bdf0f841d56f03f5/agents/Codex.md)、[Claude Code](https://github.com/openclaw/acpx/blob/886320c3c43021acb6e31509bdf0f841d56f03f5/agents/Claude.md)、[Antigravity](https://github.com/openclaw/acpx/blob/886320c3c43021acb6e31509bdf0f841d56f03f5/agents/Antigravity.md)、[DSH](https://github.com/openclaw/acpx/blob/886320c3c43021acb6e31509bdf0f841d56f03f5/agents/DeepSeekHarness.md) 所需程序、登录和拉包条件。DSH 用 `dsh --profile acp`，恢复时检查原会话空闲和工作区匹配。

**状态与交接**　[持久会话](https://github.com/openclaw/acpx/blob/886320c3c43021acb6e31509bdf0f841d56f03f5/docs/sessions.md)按工作目录和名称选择。[排队规则](https://github.com/openclaw/acpx/blob/886320c3c43021acb6e31509bdf0f841d56f03f5/docs/prompting.md)中，已有当轮运行时，`--no-wait` 让后续持久请求在队列受理后返回。默认调用者等该请求完成。排队按提交顺序处理，前项失败不会自动赋予后项业务判断。

**限制与取舍**　首次向空闲会话提交不能依赖该选项立即返回。一次性 `exec` 不接受 `--no-wait`。需要所有调用都马上返回时，另设计独立任务队列及结果存储。已有桌面会话控制权也须单独验证。

**验证方法**　分别测试空闲首条、忙时追加、拒绝授权及取消。记录工作目录、原会话、任务编号、受理时间和实际结果。超时或队列回执不计为完成。
