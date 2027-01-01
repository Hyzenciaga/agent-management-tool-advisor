# Okena

[项目主页](https://github.com/contember/okena) · 参考版本 [v0.50.1](https://github.com/contember/okena/releases/tag/v0.50.1) · [源码 b01c7815](https://github.com/contember/okena/tree/b01c7815967de93192776338fca4516aaa6e94db) · [版本索引](../versions.md)

**适用需求**　在终端工作区中定位并追问运行中的 Claude Code，或通过网页、手机读取其增量回复。

**接入与运行**　[Claude Remote](https://github.com/contember/okena/blob/b01c7815967de93192776338fca4516aaa6e94db/docs/reference/claude-remote.md#L1-L41) 默认关闭，限 Unix。启用后可从新窗格启动 Claude 或按受支持的会话 ID 恢复。网页和手机提供 Chat，桌面使用终端。[异地访问](https://github.com/contember/okena/blob/b01c7815967de93192776338fca4516aaa6e94db/docs/reference/remote.md#L5-L23)还需在线主机、隧道与配对。

**状态与交接**　[按 ID 恢复](https://github.com/contember/okena/blob/b01c7815967de93192776338fca4516aaa6e94db/crates/okena-agent-harnesses/src/lib.rs#L100-L151) Codex 与 Claude 依赖会话钩子，Codex 核对 [`--no-daemon`](https://github.com/contember/okena/blob/b01c7815967de93192776338fca4516aaa6e94db/docs/reference/agent-status.md#L555-L571)。获准使用 CLI 的调用方可通过 [`okena claude prompt` 和 `okena claude log`](https://github.com/contember/okena/blob/b01c7815967de93192776338fca4516aaa6e94db/crates/okena-cli/src/skill.md#L73-L93) 指定终端、会话和日志游标。二开可读 [Claude 终端 API](https://github.com/contember/okena/blob/b01c7815967de93192776338fca4516aaa6e94db/docs/reference/claude-remote.md#L143-L150) 的 prompt 与 transcript。

**限制与取舍**　[通用终端读写](https://github.com/contember/okena/blob/b01c7815967de93192776338fca4516aaa6e94db/docs/reference/remote.md#L155-L175)不能证明 Codex 也具备相同的结构化回读。Antigravity CLI 和 DSH 的专用控制待验。[通道回退](https://github.com/contember/okena/blob/b01c7815967de93192776338fca4516aaa6e94db/docs/reference/claude-remote.md#L199-L224)可能重复投递，重发前先核对目标日志。源码复用见[MIT 许可](https://github.com/contember/okena/blob/b01c7815967de93192776338fca4516aaa6e94db/LICENSE)。

**验证方法**　给两个同名项目中指定的 Claude 会话发带编号的测试提示。从发送前的游标取增量，检查仅目标会话新增一次问答且发起端读回完整结果。只收到 queued 时保持待确认。
