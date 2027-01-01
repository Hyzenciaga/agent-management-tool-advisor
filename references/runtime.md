# 开发环境与执行入口对照

先确定用户真正操作的入口，再选下表对应行。产品名链接到具体命令、接口、版本条件与来源。[版本索引](versions.md)记录核对依据，不代表本机已安装或联调。

多台设备共用一台执行主机时，先查[笔记本与手机远控](remote-access.md)。保留原主机和工作目录，分别核对远程访问与任务迁移。

## 对话、运行位置与交接

| 实际入口 | 忙时输入 | 保留的上下文与任务状态 | 远程访问与交接限制 |
| --- | --- | --- | --- |
| [Codex CLI](ade/codex.md) | Enter 引导当轮，Tab 排下一轮 | 服务、线程 ID、轮次与工作目录分别定位 | 恢复指定线程、向线程排队、接入运行中服务分别处理 |
| [Codex 桌面与手机](ade/codex.md) | Steer / Queue，默认值按客户端设置 | 先识别本机目录、工作树、SSH 或云任务 | 手机配对依赖在线桌面主机，仅装 CLI 或 IDE 不够 |
| [Claude Code 交互终端](ade/claude-code.md) | 普通消息可在工具结束后进入当轮，可排队的命令等到轮末 | 以会话 ID 区分恢复、接入活跃后台进程与分叉 | 保留本机进程查 Remote Control，转桌面查登录方式 |
| [Claude Desktop 的 Code](ade/claude-desktop.md) | 按实际运行环境核实，不能套用 CLI 按键 | 核查 Runs on、项目目录、分支、工作树 | 本地、SSH、WSL 与云端看到的文件可能不同 |
| [Claude Desktop 聊天与 Cowork](ade/claude-desktop.md) | 可调整进行中的工作，严格队列次序待验 | 当前对话、项目记忆、账户偏好、可访问文件各有范围 | 本机步骤依赖桌面端和授权。纯云任务可在合盖后继续 |
| [Antigravity App / CLI](ade/antigravity.md) | Queue 等轮末，Send Immediately 在当前步骤后读取 | CLI 导入 App 会话产生副本。ACP 会话另按来源判断 | Remote Control 连接本机实例，Remote Agents 在托管环境执行 |
| [DeepSeek Harness Web / 桌面](ade/deepseek-harness.md) | Web 跨会话工具默认关闭，忙时在下一接收点处理 | `message_id` 仅证明入箱。普通会话和子代理树使用不同通道 | Web 可配对同一主机。外部子代理插件创建新会话 |

## 程序调用与结果判定

| 运行端 | 继续指定任务 | 何时可以进入下一步 |
| --- | --- | --- |
| [Codex CLI / SDK / App Server](ade/codex.md) | 保存 thread ID，向活跃轮次追加时匹配 `expectedTurnId` | 查对应轮次最终状态、工具结果和文件。排队成功后仍可能未恢复 |
| [Claude Code CLI / Agent SDK](ade/claude-code.md) | 按 `session_id` 恢复。分叉会得到独立分支 | 检查 `ResultMessage` 的 `subtype`、`is_error` 及实际产物 |
| [Claude Desktop Chat](ade/claude-desktop.md) | 未核实任意原 Chat ID 可由 Agent SDK 恢复 | 只需移交内容时用经确认的材料。需要自动回原对话时先证实可写入口 |
| [Antigravity CLI / SDK / ACP](ade/antigravity.md) | CLI 保存 `conversation_id`，双向 JSON 流可维持多轮 | 检查每轮 `result`、拒绝记录和产物。退出码 0 仍可能缺少批准 |
| [DSH headless / SDK / ACP](ade/deepseek-harness.md) | 保存 `sessionId`，对齐工作区和 profile | 检查工具错误及文件结果。跨会话消息需另核回信 |

只有当轮追加需求时，核对消息时机即可。若 B 只能在 A 验收通过后执行，使用 A 的终态与验收结果决定是否提交 B。异步交接见[集成与验收](recipes.md)。比较第三方工具时同时查[接入方式](compatibility.md)。
