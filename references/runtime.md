# 按实际使用入口比较执行方式

2027-01-01 按下列一手资料核对，DSH 固定到预发布版。每次只查用户涉及的行。详情、版本条件与安装方式见[原生入口](native.md)。客户端上的按钮、命令行参数和开发接口分别取证。下列试法是建议，未逐客户端登录实测。

## 一条追问到底落在哪一轮

同一题贯穿下表。助手正在改 A，用户补一句「先别提交」，又想在 A 完成后跑 B。前一句需要及时干预，后一句依赖 A 的结果。即使当前轮接收了新消息，已执行的操作也不会自动撤回。需要硬性阻止时应预先收紧写入或发布权限。

| 实际入口 | 忙时发消息 | 上下文与状态 | 转交或接手的边界 |
| --- | --- | --- | --- |
| Codex CLI | 忙时 Enter 引导当轮，Tab 排下一轮 | 同一 thread 可以有多轮。核对目录和 thread ID | 向已有线程排队与恢复历史分开。需要确认真正运行到哪一轮 |
| Codex 桌面端的对话 | Steer 改当轮，Queue 留到下一轮。先看 Follow-up behavior 默认设置 | 队列可改顺序。区分本机目录、独立工作树和云任务 | 手机配对可接回符合条件的主机。仅用 CLI 不能完成桌面配对 |
| Claude Code 交互终端 | 忙时 Enter 先排队。工具调用结束时普通消息可能在同一轮交付。命令另有规则 | 已结束会话按 ID 恢复，正在后台跑的会话先查 attach | 严格的 A 成功后才运行 B 需要检查结果再提交。已有终端可按条件开启 Remote Control |
| Claude Desktop 的 Code 入口 | 看所选运行环境和会话。不要套用 CLI 快捷键或排队时序 | 核对本机、SSH 或云环境。工作树可选择开启，确认实际改动目录 | CLI 的 /desktop 交接后结束该终端交互。两边继续看同一运行任务时另查远控 |
| Claude Desktop 聊天与 Cowork | 新版合并入口能在任务中调整方向。没有核实可依赖的逐项队列顺序 | 项目资料、授权文件夹和当前对话分开。可查看任务进展、回答问题、停止或调整任务 | 纯云任务和依赖本机文件、应用的步骤分别判断。看见聊天不代表能操作原 CLI |
| Antigravity App / CLI | Queue 等当前轮结束，Send Immediately 在当前工具调用后送达。核对客户端设置 | 认准当前会话来源。原生远控依赖在线实例 | 只有 CLI 历史能走所核对的 agy acp 加载路径。不要把 App 或独立 IDE 的 ID 填进去 |
| DeepSeek Harness Web / 桌面 | Web 配置中的跨会话发信有单独条件。忙时在下个接收点处理，空闲则开启一轮 | message_id 证明入箱。未加载的目标可先恢复。普通会话和子代理消息通道不同 | 跨会话回复需约定回信。官方子代理插件创建新会话，不承接既有外部窗口 |

## 为自己开发时，按实际接口判断

### Codex

[消息操作](https://learn.chatgpt.com/docs/prompting)和[命令行参考](https://learn.chatgpt.com/docs/cli/reference)用于判断当前轮和下一轮。脚本顺序执行可用 [Codex SDK](https://learn.chatgpt.com/docs/codex-sdk) 的同一个 thread 反复调用 `run`，重启后按标识 `resumeThread`。要处理正在运行的任务，查 [App Server](https://learn.chatgpt.com/docs/app-server)。以 `thread/status/changed` 跟踪线程，以 `turn/started` 记录轮次。用 `turn/steer` 时校验 `expectedTurnId`，收到的 turnId 只是受理凭据。检查 `turn/completed` 的最终状态，取消也会发结束事件。不要在轮次已变时把旧纠正自动投给新任务。

### Claude Code

[交互消息时机](https://code.claude.com/docs/en/interactive-mode#queue-messages-while-claude-works)下，普通消息和 shell 命令的行为有区别。支持的版本可用 Ctrl+Enter 提前发送。若用户要求按顺序独立执行，使用[会话 API](https://code.claude.com/docs/en/agent-sdk/sessions) 保留指定的 `session_id`。按 ID 恢复、按目录继续最近会话、从旧会话分叉各有不同用途。不要对并发项目盲目继续最近一条。按[执行循环](https://code.claude.com/docs/en/agent-sdk/agent-loop)检查 `ResultMessage.subtype` 和 `is_error`，再核对测试与产物。最后一句自然语言不等于成功。

### Claude Desktop

先从用户现有描述辨认入口。出现代码差异、工作树、Runs on 等线索时查 [Code 桌面说明](https://code.claude.com/docs/en/desktop)。只说“桌面版”且答案会不同，就问“你是在普通聊天里交给 Claude 处理文件，还是打开了 Code 里的项目会话？”不要要求用户先报版本号。

[新版聊天与 Cowork](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude) 随套餐和组织设置开放。仍有模式切换时按[分开的 Cowork 说明](https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile)判断。涉及本机的步骤要求桌面应用保持打开且有相应权限。纯云任务可以在电脑关闭后继续。引用[项目记忆](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)时只用当前任务相关的内容，不能从某项偏好推断本次已授权目录。没有资料证明 Claude Agent SDK 可以按任意消费端 Chat ID 接手活跃对话。用户只要把结论带到 Code 时先试脱敏交接单。

### Antigravity

[消息设置](https://antigravity.google/docs/settings/)区分当前工具返回和整轮结束。需要自动提交多轮时，[无头 CLI](https://antigravity.google/docs/cli/headless/) 同时使用 `--input-format stream-json` 与 `--output-format stream-json`，维持一个进程，逐轮取 `result` 后再决定下一步。只开输出流不能推断也能连续输入。可查 [SDK 会话与上下文](https://antigravity.google/docs/sdk/sessions/)和[SDK 分层](https://antigravity.google/docs/sdk/overview/)中的 Conversation、步骤与上下文压缩。需长期保留的验收标准写入可追溯工件，别把所有旧消息都当作仍在模型窗口内。接编辑器前另核 [ACP 会话来源](https://antigravity.google/docs/ide/extensions/acp/)。

### DeepSeek Harness

[跨会话发信](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/docs/user/session-control.md)默认关闭。已受理后取消仍可能收到 ABORTED，先查任务号再决定是否重发。自动互回需要自行限制轮次和重复投递。脚本续问查 [headless 配置](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/bundle/headless/README.md)，保留 sessionId，查工具错误和文件结果。编辑器发起会话查 [ACP](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.4.1-alpha.1/packages/acp/acp/README.md)。使用 DeepSeek 模型不证明运行了 DSH。

## 把入口和项目放在同一张决策表里

这里只列有区分度的路径。对照[项目兼容表](choices.md)和各卡片的一手资料，不能把不同入口的优点拼成一条未核实的能力。

| 用户现在用什么、要省哪步 | 先看宿主能做到什么 | 仍有缺口时才考虑 | 一次就能看出差别的试题 |
| --- | --- | --- | --- |
| Codex 与 Claude Code 同时跑，找谁等审批 | 各自的状态、审批与远控 | [Herdr](collaboration.md) 汇总终端状态，或 [Orca](workbenches.md) 集中处理项目 | 两条任务只让一条等待批准，检查定位与拒绝是否落回正确进程 |
| 从 Claude Desktop 聊天把需求交给代码助手 | 必要时只交需求、范围和验收条件 | 团队需追踪负责人再看 [Multica](collaboration.md)。已有编程会话互审查 Codex Host 的绑定条件 | 新工单能否收到结果？若必须回到原 Chat，另验回传接口 |
| 想把 Codex CLI 和 Claude Code 旧记录搬到工作台 | 原会话 resume 保留哪一部分 | [T3 Code 或 Workmoor](workbenches.md) 核对各自导入范围 | 用一个依赖附件或工具结果的旧任务，检查恢复后能否复现 |
| Antigravity App 要让另一家接手同一段设计 | 先区分转交结果、复用历史、继续同一活跃进程 | [Paseo](workbenches.md) 或 [Kettu](components.md) 的 agy acp 只能按已核实入口判断 | 用只存在于 App 的临时编号测试，CLI 新开成功不能算接管 |
| DSH Web 希望收到另一家的一次审查 | 原生插件能否将新任务结果送回，是否允许所需操作 | 需要脚本统一提交多家时再查 [acpx](alternatives.md) | 让一次请求故意失败，核对错误能否回到原任务 |
| 多订阅，想减少切换 | 先查认证、可用额度、是否支持目标入口及账单归属 | [Magpie](components.md) 只在已核实支持的路由上比较 | 用不含项目内容的请求核对实际服务与计费。模型可用不代表能沿用订阅 |

需要二开时，先选一个可验证的小功能。比如“审查结论回原任务”只记录来源会话、任务号、基准提交、未提交改动摘要、目标执行者、受理时间和最终状态。收到审批请求交给用户，超时先查状态。只有明确成功且证据匹配才放行，失败回原处。结合[交接与回退](recipes.md)说明哪些是现成接口、哪些要自己写。
