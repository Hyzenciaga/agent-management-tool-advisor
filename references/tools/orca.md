# Orca

[项目主页](https://github.com/stablyai/orca) · 参考版本 [v1.4.329](https://github.com/stablyai/orca/releases/tag/v1.4.329) · [源码 5a6360b9](https://github.com/stablyai/orca/tree/5a6360b9346d8fe229f2f22177e8ae18d0f67cc9) · [版本索引](../versions.md)

**适用需求**　在常开主机集中运行多个项目的终端、工作树和 Agent，外出用笔记本和手机连接同一工作台。也可按需使用独立任务派发和完成回报。

**接入与运行**　[终端](https://orca.dev/docs/agents/supported)和[结构化 Chat](https://orca.dev/docs/agents/native-chat)分开配置。后者可接 Codex、Claude Code、Antigravity CLI 和 DSH。直连 SSH 或 WSL 要使用结构化 Chat，需核对托管服务。Antigravity 本地子任务的信任配置不覆盖 SSH。工作树隔离检出目录，写权限仍由运行参数决定。

**笔记本和手机远控**　[运行模式](https://orca.dev/docs/ways-to-run)中，家里的 Mac mini 可运行 Orca 桌面应用或 `orca serve`。仓库、CLI 登录、工作树和进程留在 Mac mini。笔记本通过受信任的私网连接 [Remote Orca Server](https://orca.dev/docs/remote-servers)，合盖后主机继续执行。需要完整的常驻工作台时，核对连接的是这台服务主机，不能仅凭普通 SSH 已通判定。

[移动端](https://orca.dev/docs/mobile)应配对同一台 Mac mini。Orca Relay 需要主机登录，可通过蜂窝网络连接。Local only 需要手机能经同一网络或 Tailscale 访问主机。iOS 和 Android 可查看等待状态、打开终端或支持的 Chat、查看差异、回复、处理支持的权限请求及发起任务。远程服务和移动端均标为 Beta。配对可授予文件和终端操作能力，不能当作仅查看某个仓库的权限。

**手机审批**　先查主机 Settings → Agents → Permissions 和目标会话的实际模式。手机 Chat UI 可呈现受支持的权限问题，终端模式则向原进程发按键。要手动决定时检查 Ask for approval，尤其核对自定义启动参数与旧会话。更改默认值不会改掉已有 Chat 的权限模式。

- Codex 结构化 Chat 在 Ask 模式下先只读，申请编辑时才请求批准。新的权限选择影响下一轮，已运行的动作沿用原权限。
- Claude Code 结构化 Chat 在 Full access 下可能自动批准本来会询问的操作。终端启动参数也可能跳过询问。需逐项确认时，分别在目标 Agent 和入口验证拒绝是否生效，不能以手机收到一条普通消息作为通过依据。

**状态与交接**　[历史列表](https://orca.dev/docs/agents/session-history)的 Resume 按目录和 ID 恢复受支持的会话，Resume in New Chat 可生成副本。[运行中窗格](https://orca.dev/docs/agents/native-chat)的同名操作会迁到新 Chat 并关闭对应终端。要保留同一进程，先确认窗格是否提供 Continue in Chat。

[Orchestration CLI](https://orca.dev/docs/cli/orchestration) 通过 `task-create`、`worker-start` 和 `worker_done` 关联派发与完成。按 `taskId` 识别任务，以 `dispatchId` 区分尝试。单独 `send` 缺少这条完成链路。`succeeded` 表示执行者完成了检查，即使发现缺陷也可返回该状态，验收还要读结果正文。

**限制与取舍**　[DSH 的 Chat 和 Bots](https://github.com/stablyai/orca/blob/v1.4.329/src/main/dsh/dsh-acp-launch-spec.ts) 使用 `dsh --profile acp`，终端另看 `dsh-tui`。[ACP 恢复](https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/packages/acp/acp/README.zh.md#L64-L84)不回放旧消息时，[适配层](https://github.com/stablyai/orca/blob/5a6360b9346d8fe229f2f22177e8ae18d0f67cc9/src/main/dsh/dsh-acp-launch-spec.ts#L254-L306)另读本机记录。[Antigravity IDE 历史](https://github.com/stablyai/orca/blob/5a6360b9346d8fe229f2f22177e8ae18d0f67cc9/src/shared/agent-session/lifecycle/provider-handles/antigravity-session-origin.ts#L25-L42)可作新会话参考。只需远程保活时先查原终端。扩展可看[插件接口](https://orca.dev/docs/plugins/overview)及[MIT 许可](https://github.com/stablyai/orca/blob/5a6360b9346d8fe229f2f22177e8ae18d0f67cc9/LICENSE)。

**验证方法**　远控时从笔记本在主机发起检查，合盖后改用手机蜂窝网络查看同一任务并回复。重新连回时核对主机、工作树和同一条记录。若还需独立派发，再测主线程结束本轮后能否收到完成事件，旧派发的迟到结果不得覆盖新结果。
