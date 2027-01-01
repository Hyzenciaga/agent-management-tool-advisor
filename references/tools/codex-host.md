# Codex Host

[项目主页](https://github.com/BytePioneer-AI/codex-host) · 参考版本 [v0.71.0](https://github.com/BytePioneer-AI/codex-host/releases/tag/v0.71.0) · [源码 7075e3f1](https://github.com/BytePioneer-AI/codex-host/tree/7075e3f1b22f77eac63694a1837e006bed43d452) · [版本索引](../versions.md)

**适用需求**　把已在 Host 中可定位的会话绑定成组，保留各自上下文并按需互相唤醒。若目标只是临时分工，可直接比较新增子会话的路径。

**接入与运行**　[会话来源](https://github.com/BytePioneer-AI/codex-host/blob/7075e3f1b22f77eac63694a1837e006bed43d452/docs/architecture/harness-session-import.md#L5-L14)中 Codex 原生线程可直接使用，Claude Code 支持导入。Antigravity CLI 可在 Host 内对话，外部原生历史未接入。DSH 走本机由 Host 托管的 Web，核对 V4 协议。[委派凭据桥接](https://github.com/BytePioneer-AI/codex-host/blob/7075e3f1b22f77eac63694a1837e006bed43d452/docs/harnesses/deepseek/dsh-version-validation.md#L67-L69)另要求至少 `0.2.2-rc.5`。[手机扫码](https://github.com/BytePioneer-AI/codex-host/blob/7075e3f1b22f77eac63694a1837e006bed43d452/README.md#L216-L219)需要在线执行机和对应登录。

**状态与交接**　[`#` 委派](https://github.com/BytePioneer-AI/codex-host/blob/7075e3f1b22f77eac63694a1837e006bed43d452/apps/wiki/docs/agents/delegation.md#L30-L48)创建独立子会话，主会话获通知再读取结果。[群聊成员](https://github.com/BytePioneer-AI/codex-host/blob/7075e3f1b22f77eac63694a1837e006bed43d452/docs/architecture/multi-harness-group-chat.md#L3-L22)绑定 `hostId` 与 `threadId`，成员可互相 @。既有私聊记录不会自动成为群历史。二开可先用 [`codexhost thread` 的 send、wait 和 read](https://github.com/BytePioneer-AI/codex-host/blob/7075e3f1b22f77eac63694a1837e006bed43d452/apps/wiki/docs/platform/cli.md#L18-L22)。

**限制与取舍**　两条原会话都要能映射到目标线程。引用旧内容只说明能获取上下文。必须由原 Antigravity App 线程接话时，当前导入路径不满足。自改[唤醒逻辑](https://github.com/BytePioneer-AI/codex-host/blob/7075e3f1b22f77eac63694a1837e006bed43d452/packages/host-runtime/src/group-wakes.ts)还需处理跨机身份和去重，核对[LGPL-3.0 许可](https://github.com/BytePioneer-AI/codex-host/blob/7075e3f1b22f77eac63694a1837e006bed43d452/LICENSE)。

**验证方法**　用两个空闲测试线程绑定一组。A 请求 B 检查一个标记，B 回传，A 确认后停止。核对原来两个线程都新增了轮次、没有额外子任务或非预期的私聊内容。
