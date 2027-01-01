# 从终端、编辑器到聊天入口

核对日期为 2027-01-01。比较用户想省的步骤。以下是项目文档与源码中能确认的能力，试题是建议，未在用户设备上试跑。需要指定版本、账号或联网时先标条件。

## tmux ｜ 掉线后接回原来那个终端

[手册](https://github.com/tmux/tmux/wiki/Getting-Started)区分会话、窗口、窗格和连接会话的客户端。在运行任务的主机上预先建会话，连回同一台主机、同一用户的同一个 tmux 服务，再附着到指定会话。适合 SSH 不稳、又愿意继续用命令行的人。终端里实际运行的是哪款 CLI 由用户决定。SSH 连接中断、进程退出、主机重启是三种情况，后两项不能指望重新附着来补救。

先看[会话命名与附着命令](https://github.com/tmux/tmux/blob/2e7a5911a614c06df9d59690f4e7644101721406/tmux.1)。验证时用测试会话记一行临时标识，分离再接回，检查新旧输出都在、进程仍是原来的。若只缺标识，先改会话名和状态栏。需要审阅差异、接收结构化审批卡时再看工作台。

## kitty ｜ 给每个终端留个固定位置

[窗口布局](https://sw.kovidgoyal.net/kitty/overview/)能把本机多个终端按标签、窗格排开。不同仓库固定位置，测试输出单占一窗。先确认[布局与窗口行为](https://github.com/kovidgoyal/kitty/blob/63559cbd3329e43bc9fffac8736f70ded567b9f8/docs/overview.rst)是否匹配设备。原生 CLI 仍由终端里的程序负责登录和续聊。布局能恢复到什么程度，与任务进程能否活下来分别核实。

试题是两个同名分支在相邻窗格里各输出不同的短码。隔十分钟回到指定项目，核对目录再输入。只为减少误回，先固定标题和布局。离线重连再查 tmux，缺少等待状态再查 Herdr。

## Zed ｜ 保持编辑器里的上下文

[外部 Agent](https://zed.dev/docs/ai/external-agents)通过 ACP 把对话放入编辑器面板。Claude Agent 和 Codex 分别管理自己的登录与计费。[注册表和终端线程](https://github.com/zed-industries/zed/blob/a83ce67129ca2ba66addf5f5707cd2aa775f9f5b/docs/src/ai/external-agents.md)是两条路径。直接跑 CLI 先查终端线程。Antigravity 与 DSH 的具体接入需核版本和命令。仅凭两端都写着 ACP 无法推断能恢复某条旧聊天。

用一份未保存的测试修改和一份已保存的修改，问清各入口实际看到哪一份。切换项目后再问一次，确认目录、登录和修改范围。若只需要在编辑器问答，先用现有面板或扩展，别为此多加常驻服务器。

## OpenCode ｜ 给一个项目设一个专职审查员

[项目角色示例](https://opencode.ai/docs/agents/)把审查员放在 `.opencode/agents/reviewer.md`，主助手按需调用，示例拒绝编辑和执行 shell。禁止执行命令后，审查员须另取允许读取的差异和测试报告，不能自行跑测试。先界定能读到什么，权限要按当前版本检查。

若要求只能见到差异和报告，优先把两份脱敏材料直接放进独立上下文，不挂仓库、历史或外部工具。对采用 [V2 权限规则](https://opencode.ai/docs/permissions/) 的版本，可在该角色最后加一条全拒绝规则 `{ action: '*', resource: '*', effect: deny }`，仅分析已传入的文本。规则以后匹配的为准，先核对最终配置和已有上下文。用额外的测试文件、编辑、执行命令和外部工具分别做负例。权限规则不能清除原本已带入的内容，隔离不能核实时改用独立无工具对话。

[作为 ACP 服务运行](https://opencode.ai/docs/cli/acp/)时由客户端启动独立进程。这个方向是外部编辑器调用 OpenCode。接入同一模型供应商不会自动带来其他应用的原对话、插件或订阅权益。

先用内置角色配置。试题可选一段包含边界错误的脱敏差异，要求只返回文件位置、反例和证据。确认未写文件、结论回到原对话。目标是指定另一个正在运行的终端时，改查 Orchbee 或 Herdr。

## acpx ｜ 由脚本提交任务，明确向谁等回信

[CLI](https://github.com/openclaw/acpx/blob/886320c3c43021acb6e31509bdf0f841d56f03f5/docs/CLI.md)可通过 ACP 发一次性任务，也能按工作目录和名称维护[持久会话](https://github.com/openclaw/acpx/blob/886320c3c43021acb6e31509bdf0f841d56f03f5/docs/sessions.md)。分别查 [Codex](https://github.com/openclaw/acpx/blob/886320c3c43021acb6e31509bdf0f841d56f03f5/agents/Codex.md)、[Claude](https://github.com/openclaw/acpx/blob/886320c3c43021acb6e31509bdf0f841d56f03f5/agents/Claude.md) 的适配器、[Antigravity](https://github.com/openclaw/acpx/blob/886320c3c43021acb6e31509bdf0f841d56f03f5/agents/Antigravity.md) 的运行环境与 [DSH](https://github.com/openclaw/acpx/blob/886320c3c43021acb6e31509bdf0f841d56f03f5/agents/DeepSeekHarness.md) 的 `dsh --profile acp`。核实本机依赖、登录和自动拉包限制。DSH 持久会话恢复还要求原会话已空闲且工作区匹配。

[排队参数](https://github.com/openclaw/acpx/blob/886320c3c43021acb6e31509bdf0f841d56f03f5/docs/prompting.md)有条件。已有任务在该会话运行时，追加的持久请求可用 `--no-wait` 排队并先返回。这不保证首条请求也立刻返回，且一次性的 `exec` 不支持该参数。试题分空闲首次、忙时追加、执行失败三种。让脚本记录会话名、任务号、排队及最终结果，只有拿到对应结论才算交付。必须立即释放调用方时，另评估独立任务队列和结果存储。

## OpenClaw ｜ 一个飞书群里有几条不同需求

[飞书插件](https://docs.openclaw.ai/channels/feishu)可以让机器人收私信和群消息。先检查[谁能触发](https://github.com/openclaw/openclaw/blob/e2d28ec6151213ac85e13394425adc7414bca713/docs/channels/feishu/access-control.md)，再查[消息按什么分到不同会话](https://github.com/openclaw/openclaw/blob/e2d28ec6151213ac85e13394425adc7414bca713/docs/channels/feishu/advanced-configuration.md)。`groupSessionScope` 选 `group_topic` 可以按话题分开，缺少话题信息时退回群会话。还要分发言人时查 `group_topic_sender`。回复出现在话题里、不同人的执行权限分离要分开验证。

要在聊天里调编程工具，查[原生 Codex 插件与 ACP 路径](https://github.com/openclaw/openclaw/blob/e2d28ec6151213ac85e13394425adc7414bca713/docs/tools/acp-agents.md)。外部 ACP 工具另看后端、允许清单和权限，不能把 acpx 的适配清单当作每个频道的承诺。先用两个话题和一条普通群消息验证路由、可见范围与失败回信。若只要飞书连一台开发机，同条件对照 Larkline。若靠工单流转，另查 Multica。

## Hermes Agent ｜ 把每次都要解释的做法留下来

[消息网关](https://hermesagent.com/docs/user-guide/messaging)提供多端入口。[持久记忆](https://hermesagent.com/docs/user-guide/features/memory)保存少量长期事实和偏好，历史搜索用于查原话，[Skills](https://hermesagent.com/docs/user-guide/features/skills)适合反复执行的步骤。先判断用户要留下结论、出处，还是可复用的操作。跨工具拿回某个现有会话须另查对应桥接，不能凭模型名称断定。

先把正式项目规则放进版本库。用项目 A、B 相反的发布约定开两轮测试，随后只更新 A，观察新会话能否引用新约定且不影响 B。明确允许记住的范围及清除方式。只需搜原话时先看 déjà vu，只需沿用当前项目的规则时先用项目说明。
