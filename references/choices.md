# 从上一次人工操作筛候选

只有单人做法和现有入口仍解决不了一个具体问题，或用户明确要求横向比较时，才查这张表。单个助手能做完就停止选型。即使需要新的操作界面，也先按一个执行者评估。

资料截至 2027-01-01。先用这份索引缩小范围，给建议时引用对应卡片中的来源。判断时先看[原生能力](native.md)。候选包含上一期的 Orca 和从讨论中选出的 24 个项目。Hermes、Codync 等短名按候选理解，若指向会影响结论，先核对项目地址。在相同条件下比较，不能按支持项数量投票。

新合入的项目见 [社区项目](community.md)。按用户想省的动作筛选，与下表同类方案一起比较。

## 先匹配少掉的那一步

| 我上次不得不做的事 | 先用手上的工具试什么 | 仍有缺口时读哪张卡 | 如何证伪 |
| --- | --- | --- | --- |
| 逐个问谁在等我 | 项目、分支、下一步写进标题，只提醒阻塞 | Herdr 列状态、kitty 和 Okena 排窗格、Alma 读 Herdr、Kettu 看差异，已有 Orca 先试 Needs You | 回来先找到两条待答项，漏一条或错回就查原因 |
| SSH 断开，回来得全部重跑 | 先确认任务进程是否存活 | 预先在远端开 tmux，想看等待状态再查 Herdr | 网络断开与重启主机分别看，能否接回同一进程 |
| 切换编辑器和终端找对应文件 | 先看现有 IDE 扩展 | Zed 的 Agent 面板与终端线程对照 | 能看见未保存编辑吗，项目是否正确 |
| 修 A 时把 B 的文件改了 | 分出独立工作树、测试数据和端口，限制各自写入 | Orca、T3 Code 或 Workmoor 按目录隔离 | 同名文件改两份，查哪个目录出现哪份改动 |
| 出门只想知道有没有卡住 | 现有通知带项目和原因，保留电脑审批 | 需要看差异或操作时，先核原生远程，再比 Paseo、T3 Code、Orca、Kettu | 手机只能看到“完成”，能否作出这一次决定？ |
| 从聊天切回电脑、找仓库、再回聊天 | 先约定项目和负责人的对应关系 | 飞书开发机看 Larkline，多渠道与话题路由看 OpenClaw，跨端延续个人习惯看 Hermes Agent，工单看 Multica | 两个同名任务是否发串，谁能批准、失败交给谁 |
| 每次都要指定另一个角色或写脚本传话 | 先查原生子代理与输出格式 | 项目内角色看 OpenCode，脚本调用多种编程助手看 acpx | 只读审查是否有证据，提交成功后结果回哪里 |
| 给第二家转发一次改动 | 在脱敏副本上做一次只读评审。Claude Code 可查 OpenAI 插件，DSH 可查原生扩展 | 需要交给指定现有线程时再看 Codex Host、Orchbee、Paseo。常驻角色间求助看 Codync、Orca | 不转述、不追问，原处能否收到针对同一版本的异议 |
| 想让验收能拦住错误 | 先写失败用例和必过 CI | RigLock 查证据和放行条件 | 错版、修复版、无证据版能否分清 |
| 翻三个客户端找旧决定 | 先读项目内有效规则并找原文 | 查过去看 déjà vu，保留有效规则看 Mnemon，复用多步做法看 Hermes Agent | A 更新后 B 不受影响，A 不再采用旧规则 |
| 每天查额度、换服务 | 先记一份合格交付的实际用量和返工 | 只看额度先查现有工具，确实要切请求再看 Magpie | 在允许范围内少几次切换，合格率有没有降 |
| 来回复制屏幕里的报错 | 选中、复制、只交给当前助手 | macOS 桌面选区和框选看知了 | 是否只取目标内容，能否中止，是否值得额外授权 |

## 先确定 Claude Desktop 用的是哪一种入口

- 普通聊天或 Cowork 先查[桌面技能与项目授权](native.md)。需要看文件、处理本机资料或在手机追问时，先核可用的原生入口。
- 使用桌面 Code 时，确认运行环境、项目路径和会话类型，再查下表 Claude Code 列。该列只说明所列接入方式。调用 Claude Code SDK 或打开 CLI 不足以证明可以接管现有桌面 Code 会话。
- 如果要求控制已有 Chat 或 Cowork 对话，下表各项均不默认满足。只需带走结论可用人工确认的交接单；必须自动回到原对话时，按[任务交接对照](runtime.md)核实目标标识、可写入接口、触发条件和完成事件。未证实则标待验。

## 各家到底接到哪一层

下表的 Chat 指由该工具显示的结构化对话。CLI 是终端程序。ACP 是客户端与 Agent 沟通的协议。除非另有证据，默认只评估发起新任务。打开终端、显示记录、发出新请求、恢复旧会话、唤醒正在工作的对端是五个不同问题。“待验”不能当肯定或否定。

| 项目和详细出处 | Codex | Claude Code | Antigravity | DeepSeek Harness | 最易误判的一步 |
| --- | --- | --- | --- | --- | --- |
| [Orca](workbenches.md) | Chat 与 CLI | Chat 与 CLI | Chat 与 agy | Chat 走 ACP，终端另配 | 本地与纯 SSH 会有差异，重开和复制看菜单 |
| [T3 Code](workbenches.md) | 内置，能导入 | 内置，能导入 | 内置 | 官方有通用 ACP 配法 | 切换 Agent 会新开底层会话 |
| [Workmoor](workbenches.md) | 内置，能导入 | 内置，能导入 | 内置，另核登录 | 官方有通用 ACP 配法 | 桌面 SSH 保留，手机端移除 |
| [Paseo](workbenches.md) | app-server | Agent SDK | agy acp | 自定义 ACP 待验 | 给既有 Agent 发问要说明回信地址 |
| [Herdr](collaboration.md) | 终端 | 终端 | 终端 | 查 dsh-tui | 关窗口、关窗格、重启主机后果各异 |
| [Alma](components.md) | 可读 Herdr 记录 | 可读 Herdr 记录 | 可读 agy 记录 | 结构化解析待验 | 另有 Alma 自己的对话 |
| [Okena](collaboration.md) | 终端 | 终端，另有专用控制 | 终端入口 | 具体启动方式待验 | 专用控制默认关，限 Unix 上的 Claude |
| [Kettu](components.md) | 具名集成 | 具名集成 | agy acp | dsh SDK，查版本 | 共用分屏与共享历史分开验 |
| [Codex Host](collaboration.md) | 原生线程 | 可导入 | CLI，外部历史受限 | 有条件导入 | 群内绑定已有会话与新派子任务分开 |
| [Orchbee](collaboration.md) | 终端派活 | 终端派活 | 终端与 Chat | 按普通终端待验 | 取到屏尾未必是完整答复 |
| [Codync](components.md) | Bot | Bot | Bot，核 agy 接入方式 | Bot，需 ACP | 内部线程与原厂 App 的既有会话分开 |
| [Larkline](collaboration.md) | 内置驱动 | 内置驱动 | ACP 预设 | 自定义 ACP 待验 | 查群成员权限和默认执行级别 |
| [Multica](collaboration.md) | 任务运行器 | 任务运行器 | 任务运行器 | 需匹配桥版本 | 看板留痕与接手原聊天分开 |
| [知了](components.md) | 原聊天待验 | 原聊天待验 | 原聊天待验 | 原聊天待验 | 已核实的是桌面采集与自有助手 |
| [RigLock](components.md) | 项目规则 | 项目规则 | 项目规则 | 驱动待验 | 规则文件与强制执行分开 |
| [Magpie](components.md) | 网关适配 | 网关适配 | CLI 网关 | 网关适配 | 切换请求与切换 Agent 无关 |
| [déjà vu](components.md) | 索引、交接 | 索引、交接 | 索引、交接 | 索引、交接 | DSH 的 Resume 一栏与 Handoff 不同 |
| [Mnemon](components.md) | 钩子 | 钩子 | 自动接入待验 | 另有插件 | 先核实每个项目选的记忆库 |
| [tmux](alternatives.md) | 终端 | 终端 | 终端 | 核具体命令 | 持续运行要求服务、主机及进程还在 |
| [kitty](alternatives.md) | 终端 | 终端 | 终端 | 核具体命令 | 布局与进程驻留是两回事 |
| [Zed](alternatives.md) | ACP 入口 | Claude Agent | 自定义接入待验 | 自定义接入待验 | 终端线程与编辑器里的对话要分开看 |
| [OpenCode](alternatives.md) | 原会话待验 | 原会话待验 | 原会话待验 | 原会话待验 | 它自身可作为 ACP 服务，项目角色在它内部运行 |
| [acpx](alternatives.md) | 适配器 | 适配器 | ACP 运行环境 | dsh 走 ACP | 忙时排队与拿到结论分开验 |
| [OpenClaw](alternatives.md) | Codex 插件 | 外接 ACP | 需核后端 | 需核后端 | 聊天分话题与执行授权是两项配置 |
| [Hermes Agent](alternatives.md) | 原会话待验 | 原会话待验 | 原会话待验 | 原会话待验 | 自身网关、技能与记忆和他家原会话分开验 |

同名服务不能互相替代。尤其注意 DeepSeek 模型、DeepSeek 网页、DSH 的 Web、headless、SDK、ACP、第三方终端界面。用户说 Chat 时先从上下文辨认入口。只有选型会因此改变且无法推断时，问一个问题，例如“需要回到原来的对话吗？”
