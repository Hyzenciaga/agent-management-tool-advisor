# Codync

[项目主页](https://github.com/leepokai/Codync) · 参考版本 [v2.67.0](https://github.com/leepokai/Codync/releases/tag/v2.67.0) · [源码 a252175b](https://github.com/leepokai/Codync/tree/a252175b07bbd5a001b638ceffe3c8d6e4709ef4) · [版本索引](../versions.md)

**适用需求**　多个常驻 Bot 各有目录和权限，需要彼此请求一次复核并收回结果。也可按登录档案查看部分工具的额度，先核对支持范围。

**接入与运行**　[官方 Agent 表](https://www.codync.dev/docs/agents)与[后端登记](https://github.com/leepokai/Codync/blob/a252175b07bbd5a001b638ceffe3c8d6e4709ef4/host/crates/agent/src/backends/catalog.rs)覆盖 Claude Code、Codex、Antigravity 和 DSH。核对本机执行程序、登录方式与版本。DSH 需要 ACP，Antigravity 另分 CLI 和服务路径。通过 `agy` 查看账号额度需核对最低版本 1.5.22。

**状态与交接**　[群聊](https://github.com/leepokai/Codync/blob/a252175b07bbd5a001b638ceffe3c8d6e4709ef4/README.md#L89-L94)可让多名成员各自作答后再汇总。单独求助用[内置 team MCP](https://github.com/leepokai/Codync/blob/a252175b07bbd5a001b638ceffe3c8d6e4709ef4/docs/features/bot-collaboration.md) 的 `send_message`，返回 `requestId` 和 `queued`。接收者按自己的目录与权限处理，答复、失败或取消可作为新轮次送回请求方。

**限制与取舍**　Bot 的线程与原厂桌面客户端的历史需分开评估。请求链默认没有跳数上限，应限制轮数并规定谁结束讨论。停止发起方未必撤销已受理请求，取消和丢弃回信要区分。远程使用需核对主机和中继。

**验证方法**　让 B 无权读取一份脱敏测试文件，检查 A 收到与原 `requestId` 对应的失败说明。另以获准片段复核一次，确认只返回一轮完整结果。
