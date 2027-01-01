# 开发环境与工具接入方式

表中记录工具通过什么入口接触开发环境。工具自有 Chat、原厂客户端里的活跃会话、历史导入、模型网关和规则文件各自独立。ACP 是客户端驱动 Agent 的协议，MCP 用于提供工具等能力。只确认其中一层时，不推断其他层的能力。

[Claude Desktop](ade/claude-desktop.md) 的普通 Chat 与 Cowork 暂无通用的原会话接管依据。桌面 Code 要查执行环境及会话标识，再对照 Claude Code 列。SDK 可发起新任务，仍需单独证明能写回指定的既有桌面会话。

多台设备共同操作一台主机时，先查[远程连接与手机权限](remote-access.md)。下表只描述工具如何接入开发环境。

## 工作台与终端

| 工具 | Codex | Claude Code | Antigravity | DeepSeek Harness | 决定性限制 |
| --- | --- | --- | --- | --- | --- |
| [Orca](tools/orca.md) | Chat、CLI | Chat、CLI | Chat、agy | Chat 用 ACP，终端另配 | 历史菜单与运行中窗格的恢复行为不同 |
| [T3 Code](tools/t3-code.md) | 内置、导入 | 内置、导入 | 内置 | 通用 ACP 配置 | 导入裁剪历史，换执行器另开底层会话 |
| [Workmoor](tools/workmoor.md) | 内置、导入 | 内置、导入 | 内置、另核登录 | 通用 ACP 配置 | 保留桌面 SSH，移除手机端 |
| [Paseo](tools/paseo.md) | App Server | Agent SDK | agy acp | 自定义 ACP 待验 | 给既有 Agent 发消息需另指明回信目标 |
| [Kettu](tools/kettu.md) | 具名集成 | 具名集成 | agy acp | SDK，核对受管版本 | 工作树、会话、审批需指向同一版本 |
| [Herdr](tools/herdr.md) | 终端 | 终端 | agy | 核对 dsh-tui | 关闭窗格可能结束任务 |
| [Okena](tools/okena.md) | 终端、按 ID 恢复 | 终端、专用控制 | 终端 | 启动待验 | Claude 专用控制默认关闭，限 Unix |
| [Alma](tools/alma.md) | 读 Herdr 记录 | 读 Herdr 记录 | 读 agy 记录 | 解析待验 | 对话视图依赖原服务 |
| [Zed](tools/zed.md) | ACP | Claude Agent | 自定义接入待验 | 自定义接入待验 | 编辑器面板和终端看到的文件可能不同 |
| [tmux](tools/tmux.md) | 终端 | 终端 | 终端 | 取决于具体命令 | 保活要求主机、服务和进程都在 |
| [kitty](tools/kitty.md) | 终端 | 终端 | 终端 | 取决于具体命令 | 窗口布局无法保证进程存活 |

## 协作与分发

| 工具 | Codex | Claude Code | Antigravity | DeepSeek Harness | 决定性限制 |
| --- | --- | --- | --- | --- | --- |
| [Multica](tools/multica.md) | 任务运行器 | 任务运行器 | 任务运行器 | 桥 `b0e50751` 排除 `0.4.1-alpha.1` | 恢复失败可新建会话 |
| [Codex Host](tools/codex-host.md) | 原生线程 | 可导入 | CLI，外部历史受限 | V4、条件导入 | 绑定已有线程与新建子任务分别核对 |
| [Orchbee](tools/orchbee.md) | 终端 | 终端 | 终端和 Chat | 普通终端待验 | 读取终端末尾可能丢失答复 |
| [Codync](tools/codync.md) | Bot | Bot | Bot，核对入口 | Bot 需 ACP | Bot 线程与原厂 App 分开 |
| [Larkline](tools/larkline.md) | 内置驱动 | 内置驱动 | ACP 预设 | 自定义 ACP 待验 | 群会话归属和每次写入的权限分别验证 |
| [acpx](tools/acpx.md) | 适配器 | 适配器 | ACP | ACP | 已有忙会话才适用排队提前返回 |
| [OpenClaw](tools/openclaw.md) | Codex 插件 | 外接 ACP | 后端待验 | 后端待验 | 消息路由与执行权限分开配置 |

## 其他入口、路由与项目规则

| 工具 | 能力所在位置 | 与 ADE 的关系 |
| --- | --- | --- |
| [OpenCode](tools/opencode.md) | 项目角色、权限、ACP 服务 | 外部客户端可调用 OpenCode。原厂活跃聊天的接管待验 |
| [Hermes Agent](tools/hermes-agent.md) | 自有网关、记忆、Skill | 外部会话需要对应桥接 |
| [知了 Desktop AI](tools/zhiliao.md) | macOS 选区、屏幕与自有助手 | 采集内容的能力不包含指定原会话的回写保证 |
| [RigLock](tools/riglock.md) | 项目规则、验收记录与检查 | Codex、Claude Code、Antigravity 查项目规则，DSH 驱动待验 |
| [Magpie](tools/magpie.md) | 请求网关 | 覆盖 Codex、Claude Code、Antigravity CLI、DSH 的请求配置，核对账号使用条件和实际计费 |
| [déjà vu](tools/deja-vu.md) | 索引、恢复和交接 | Codex CLI、Claude Code、Antigravity 有 Resume 与 Handoff。DSH 只列 Handoff |
| [Mnemon](tools/mnemon.md) | 记忆库及钩子 | Codex、Claude Code 有钩子。DSH 另用插件。Antigravity 自动接入待验 |

「待验」表示现有资料不足。具体结论引用工具详情中的一手资料，核对[版本](versions.md)和[实际运行端](runtime.md)。
