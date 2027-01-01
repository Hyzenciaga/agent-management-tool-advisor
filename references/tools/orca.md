# Orca

[项目主页](https://github.com/stablyai/orca) · 参考版本 [v1.4.329](https://github.com/stablyai/orca/releases/tag/v1.4.329) · [源码 5a6360b9](https://github.com/stablyai/orca/tree/5a6360b9346d8fe229f2f22177e8ae18d0f67cc9) · [版本索引](../versions.md)

**适用需求**　多仓库并行开发时，把工作树、终端、结构化对话和待处理任务放在同一工作台。需要由主任务派发独立工作并接收完成事件时，可使用其任务接口。

**接入与运行**　[终端](https://orca.dev/docs/agents/supported)和[结构化 Chat](https://orca.dev/docs/agents/native-chat)分开配置。后者可接 Codex、Claude Code、Antigravity CLI 和 DSH。直连 SSH 或 WSL 要使用结构化 Chat，需核对托管服务。Antigravity 本地子任务的信任配置不覆盖 SSH。工作树隔离检出目录，写权限仍由运行参数决定。

**状态与交接**　[历史列表](https://orca.dev/docs/agents/session-history)的 Resume 按目录和 ID 恢复受支持的会话，Resume in New Chat 可生成副本。[运行中窗格](https://orca.dev/docs/agents/native-chat)的同名操作会迁到新 Chat 并关闭对应终端。要保留同一进程，先确认窗格是否提供 Continue in Chat。

[Orchestration CLI](https://orca.dev/docs/cli/orchestration) 通过 `task-create`、`worker-start` 和 `worker_done` 关联派发与完成。按 `taskId` 识别任务，以 `dispatchId` 区分尝试。单独 `send` 缺少这条完成链路。`succeeded` 表示执行者完成了检查，即使发现缺陷也可返回该状态，验收还要读结果正文。

**限制与取舍**　[DSH 的 Chat 和 Bots](https://github.com/stablyai/orca/blob/v1.4.329/src/main/dsh/dsh-acp-launch-spec.ts) 使用 `dsh --profile acp`，终端另看 `dsh-tui`。[ACP 恢复](https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/packages/acp/acp/README.zh.md#L64-L84)不回放旧消息时，[适配层](https://github.com/stablyai/orca/blob/5a6360b9346d8fe229f2f22177e8ae18d0f67cc9/src/main/dsh/dsh-acp-launch-spec.ts#L254-L306)另读本机记录。[Antigravity IDE 历史](https://github.com/stablyai/orca/blob/5a6360b9346d8fe229f2f22177e8ae18d0f67cc9/src/shared/agent-session/lifecycle/provider-handles/antigravity-session-origin.ts#L25-L42)可作新会话参考。只需远程保活时先查原终端。扩展可看[插件接口](https://orca.dev/docs/plugins/overview)及[MIT 许可](https://github.com/stablyai/orca/blob/5a6360b9346d8fe229f2f22177e8ae18d0f67cc9/LICENSE)。

**验证方法**　在测试工作树让主任务派发一次只读检查，主会话本轮结束后不再追问。核对目标目录、完成事件和原线程唤醒，旧派发的迟到结果不得覆盖新结果。
