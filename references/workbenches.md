# 四款工作台的会话与回传能力

核查于 2027-01-01。以下按文档和代码核查，未安装实测。验收仅用无密钥、已有 README 的干净临时 Git 仓库，另开测试会话。新建对话可能消耗额度，运行前选逐项审批，只允许读取测试仓库，不写文件、不提交、不对外发消息。测试后检查 `git status --porcelain` 仍为空。任何“导入”都要分别核对原会话 ID、能否接着回答、历史是否可见。只答对暗号也可能是复制了上下文。

版本提示　T3 Code [v0.1.18 的安装页](https://github.com/pingdotgg/t3code/blob/v0.1.18/docs/user/install.md)未列出下文的导入上限，[同版扫描器](https://github.com/pingdotgg/t3code/blob/v0.1.18/apps/server/src/project/AgentSessionScanner.ts#L94-L103)已有对应限制。Orca 的 DSH 接入代码与 [v1.4.329](https://github.com/stablyai/orca/blob/v1.4.329/src/main/dsh/dsh-acp-launch-spec.ts) 一致，Paseo 的编排说明与 [v0.23.2](https://github.com/getpaseo/paseo/blob/v0.23.2/public-docs/orchestration.md) 一致。

## Orca ｜ 在 CLI 与 Chat 之间切换，让代理主动回报结果

**什么时候选**　你想接着用原来的 CLI 对话，还想让 Claude Code 派 Codex 到独立 worktree 复核。只想远程开个 shell，用不上它的任务、回执和历史管理。启动前检查 [Agents 权限和实际启动参数](https://orca.dev/docs/agents/supported)，worktree 只隔离检出的文件。

**能接到哪一步**　[结构化 Chat](https://orca.dev/docs/agents/native-chat) 覆盖 Codex、Claude Code、Antigravity CLI 和 DeepSeek Harness（DSH）。DSH 的 Chat 和 Bots 用官方 `dsh --profile acp`，终端另用 `dsh-tui`。[启动代码](https://github.com/stablyai/orca/blob/5a6360b9346d8fe229f2f22177e8ae18d0f67cc9/src/main/dsh/dsh-acp-launch-spec.ts#L254-L306)另读本地日志导入历史，因为 [DSH 的 ACP](https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/packages/acp/acp/README.zh.md#L64-L84) 能恢复非活跃会话，却不回放旧消息。

[会话历史](https://orca.dev/docs/agents/session-history)里的 Resume 可按原目录和 ID 重开受支持的 CLI。从历史菜单选 Resume in New Chat 会打开副本。注意[运行中窗格的同名菜单](https://orca.dev/docs/agents/native-chat)，这里的 Resume in New Chat 会把对话移到新的结构化 Chat 并关闭仍在运行的对应终端。只想把同一终端进程显示成聊天时，用受支持窗格里的 Continue in Chat。[Antigravity IDE 的旧记录](https://github.com/stablyai/orca/blob/5a6360b9346d8fe229f2f22177e8ae18d0f67cc9/src/shared/agent-session/lifecycle/provider-handles/antigravity-session-origin.ts#L25-L42)可作为新 CLI 会话的参考。本地可直接开 Chat，直连 SSH 或 WSL 需托管 Orca 服务才能用结构化 Chat。Antigravity 本地子任务的信任配置也不覆盖 SSH。

**二开和验收**　[MIT 源码](https://github.com/stablyai/orca/blob/5a6360b9346d8fe229f2f22177e8ae18d0f67cc9/LICENSE)。先用 [Orchestration CLI](https://orca.dev/docs/cli/orchestration) 的 `task-create`、`worker-start` 与 `worker_done`，按 taskId 和 dispatchId 区分重试。让 Orca 内的 Claude 只派一位 Codex 读 README 首行并回报。主线程先结束本轮，不手动追问。看到子任务完成、主线程被唤醒并准确复述首行才算通过。单向 `send` 不保证收到回执。

## T3 Code ｜ 白天在电脑开线程，出门用手机批下一步

**什么时候选**　你能让存代码的主机醒着，想在手机、网页和桌面继续同一项工作。主机需登录代理并运行桌面端或后台服务。[T3 Connect、私网配对和桌面 SSH](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/docs/user/remote-access.md) 是不同入口。电脑休眠时，手机不能替它跑任务。

**能接到哪一步**　除主机终端外，Codex、Claude Code、Antigravity 都有内置对话入口。DSH 走[通用 ACP](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/docs/user/providers-acp.md)，添加本地命令 `dsh`，参数分两行填 `--profile` 和 `acp`。有 List sessions 也要另测回放。[项目导入](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/docs/user/install.md#L91-L95) 可找近 30 天活跃的 Claude Code、Codex 和 Pi 会话，首问和近期消息合计最多 200 条，附件及工具活动略过。[导入器](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/apps/server/src/project/AgentSessionImporter.ts#L284-L311)保存原生恢复标识。[中途换代理](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/docs/user/composer.md#L59-L61)则另建会话，只带选定历史。

**回传和二开**　[内部委派](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/docs/user/subagents.md)可跨模型，供应商自己的子代理在界面只读。[外部 MCP](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/docs/user/outside-agents.md) 用 `t3_thread_launch` 加 `t3_thread_wait` 或 `t3_thread_read`。[事件订阅](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/apps/server/src/mcp/McpHttpServer.ts#L2225-L2247)可通知客户端，外部聊天仍需自行安排唤醒。授权覆盖环境，项目 ID 只选目标。源码 [MIT，品牌另计](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/README.md#L73-L88)。改[驱动](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/docs/internals/03_providers.md)需维护会话隔离、取消和权限同步。

**验收**　在临时项目用 Codex CLI 留一个随机暗号并退出，先添加项目，再从 Settings → Projects 只导入测试项目。手机打开该线程，只问“暗号是什么”。桌面与手机应显示同一回复，核对原生 ID 后再判是否原会话。

## Workmoor ｜ 保留本地多代理线程，自己掌握更新节奏

**什么时候选**　你想沿用 T3 Code 的线程和 worktree，又希望服务只监听本机。[Workmoor 项目说明](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/README.md)将它称为基于 T3 Code 的非官方 MIT 衍生版。它用独立的 `~/.t6`，移除了手机端、账号系统、云中继和自动更新。代理请求、版本检查等仍会联网。需要手机端或现成安装包时，先看其他选项。

**能接到哪一步**　有集成终端，也有 Codex、Claude Code 和 [Antigravity](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/docs/user/providers-antigravity.md) 对话。后者单独登录，别拿 IDE 的登录状态当凭据。DSH 用[本地 ACP 命令](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/docs/user/providers-acp.md) `dsh` 加两个参数 `--profile`、`acp`。[项目扫描](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/apps/server/src/project/AgentSessionScanner.ts#L94-L103)与[导入代码](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/apps/server/src/project/AgentSessionImporter.ts#L263-L290)可找近 30 天的 Claude 和 Codex 记录并保留恢复标识。[中途换代理](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/docs/user/portable-handoffs.md)初始历史预算默认 1.6 万 token，不带附件和原始工具状态。

**远程与二开**　[桌面 SSH](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/docs/user/ssh-machines.md) 需要对端运行兼容版 Workmoor 并登录代理，SSH 密钥须可免交互使用。[需从源码构建](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/docs/user/install.md)，[依赖版本](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/package.json)锁定 Node 26.15.1 和 pnpm 12.26.0，后续需自行跟进上游修复。内部用 `delegate_task`，[本机外部 MCP](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/docs/user/outside-agents.md) 用 `t6_thread_launch` 和 `t6_thread_wait`，事件订阅需续期。

**验收**　测试线程中让 Claude 记个暗号，等它空闲后原线程切到 Codex，只问暗号。再用 [`t6 thread show <线程ID> --json`](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/apps/server/src/cli/thread.ts#L1390-L1430) 核对两次回复和来源。答对证明短对话交接有效，不证明共享了底层会话。

## Paseo ｜ 从手机查看主机任务，给已有代理直接发消息

**什么时候选**　你想在外面看终端和差异，或让代理互相提问。代码、CLI 和登录都在运行 Paseo daemon 的主机上。[桌面与 CLI 的 SSH 隧道](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/public-docs/server/remote-access.md)要求对端服务已启动，手机可走中继或 Tailscale。主机关机后无法继续。

**能接到哪一步**　有独立终端。[内置对话](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/public-docs/providers/index.md)分别调用 Codex app-server、Claude Agent SDK 和 Antigravity 的 `agy acp`。[Codex](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/packages/server/src/server/agent/providers/codex-app-server-agent.ts#L9451-L9526)、[Claude](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/packages/server/src/server/agent/providers/claude/agent.ts#L2287-L2303)、[Antigravity CLI](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/public-docs/providers/antigravity.md#L63-L68) 有旧会话导入依据。DSH 仅列为[自定义 ACP](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/public-docs/providers/custom.md#L154-L172) 待测项，配置示例为 `agents.providers.dsh` 下的 `{"extends":"acp","label":"DSH","command":["dsh","--profile","acp"]}`。

**回传与二开**　[内置编排](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/public-docs/orchestration.md)中，`create_agent` 创建的附属子代理默认订阅完成通知。给已有代理用 `send_agent_prompt`，需要回信就附发送方 ID。人在终端运行 `paseo send` 默认会打断进行中的回合。[外部 HTTP MCP](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/public-docs/mcp.md#L83-L91) 默认关闭。[Apache-2.0，第三方组件另计](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/LICENSE#L1-L8)。接[TypeScript SDK](https://github.com/getpaseo/paseo/blob/3488aee0ed142fb5d231dabfb001b97d7188fdd3/public-docs/sdk/index.md#L59-L92)时，`agents.create` 返回只代表会话已建，用 `waitForFinish()` 分辨完成、待审批、失败和超时。

**验收**　同一主机开两个空闲测试对话，复制双方的 agent ID。让 Claude 按 ID 请 Codex 读 README 首行，并按 Claude 的 ID 回信。两边记录能对应、原 Claude 线程收到正确首行才通过。
