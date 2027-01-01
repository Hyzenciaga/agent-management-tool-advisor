# 容易被低估的八个项目

2027-01-01 按仓库当时的提交核对。每个链接指向当次快照或官方在线说明。上线版、商店版和源码分支可能有差异。凡涉及组合，先分清谁保管任务，谁只是显示内容。下面的试法是验收建议。

## Alma · 在手机上读 Herdr 里那条对话

已经用 Herdr 管终端，又常从手机回应时，先检查是否能显示实际用的 Agent。Alma 可以用自己的模型聊天，也可连接运行中的 Herdr 服务，把面板里的记录画成对话。后一路[列明可解析 Claude Code、Codex、Antigravity CLI 等](https://github.com/yetone/alma/blob/1cbd573bf4e6d80d50cabf693fad7a95ac470a6a/website/docs-src/zh/features/herdr.md)，可以切回实时屏幕。该清单未列 DSH 的结构化解析，普通终端可见性另验。不要把读到会话记录写成接管外部桌面端。

[桌面端和移动端](https://github.com/yetone/alma/blob/1cbd573bf4e6d80d50cabf693fad7a95ac470a6a/README.md)要区分。iPhone 下载入口列为 TestFlight，远程操作要有可连接且醒着的电脑。合盖休眠仍可能发生。若只想瞄一眼项目是否完成，先看 Herdr 自己的状态提示。要做定制，先看 MIT 仓库的 [Herdr 当前 Agent 识别](https://github.com/yetone/alma/blob/1cbd573bf4e6d80d50cabf693fad7a95ac470a6a/server-go/internal/herdr/agent_current.go)，把状态、来源面板和最后活动时间串起来，别维护第二份对话历史。

**试一下**　让同名项目的两个面板各显示不同随机短词，其中一个等待回答。手机应能辨出待答项、打开正确面板、只回到该面板。再检验合盖时会怎样，避免把过期状态看成任务仍在跑。

## Kettu · 分屏、审批和工作流放在一起

适合既要一边看改动一边答问题，又准备使用流程图和人工检查点的人。[产品说明](https://github.com/KettuAI/Kettu/blob/6073550c93e2ba4f1b87ed13b4b4338a9f74642b/README.md#L123-L203)列出最多九个分屏、自动 Git 工作树、文件差异与审批卡，以及移动和网页客户端。只要一个普通终端时，这套功能带来的学习成本也要算进去。

Codex 和 Claude Code 有具名集成。看似同样的聊天框，[Antigravity 启动 agy acp](https://github.com/KettuAI/Kettu/blob/6073550c93e2ba4f1b87ed13b4b4338a9f74642b/src/agent-host/agents/antigravity.ts)，[DeepSeek Harness 用 dsh 的 SDK 配置](https://github.com/KettuAI/Kettu/blob/6073550c93e2ba4f1b87ed13b4b4338a9f74642b/src/agent-host/agents/deepseek.ts)，后者在代码里对包版本有限制。能开新会话与能导入原 App 中仍在运行的会话要分开验。对外只需一个待办视图时，先看 [MIT 的插件 API 与本地测试工具](https://github.com/KettuAI/Kettu/blob/6073550c93e2ba4f1b87ed13b4b4338a9f74642b/packages/plugin-api/README.md) 的 sessions.list，核对返回字段和授权范围。主程序是 [AGPL-3.0](https://github.com/KettuAI/Kettu/blob/6073550c93e2ba4f1b87ed13b4b4338a9f74642b/LICENSE)，另有 [affectUI 文件及附加许可](https://github.com/KettuAI/Kettu/blob/6073550c93e2ba4f1b87ed13b4b4338a9f74642b/LICENSE-EXCEPTION)，不能套用插件包的许可判断整个产品。

**试一下**　用两份同名文件、两个不同工作树，只允许其中一份的测试变更。在手机或网页端先拒绝一次，检查路径、差异、对应任务的反馈和另一份副本是否保持不变。

## Codync · 让另一个 Bot 接到请求并把答复带回来

[官方 Agent 表](https://www.codync.dev/docs/agents)和[后端登记表](https://github.com/leepokai/Codync/blob/a252175b07bbd5a001b638ceffe3c8d6e4709ef4/host/crates/agent/src/backends/catalog.rs)都涉及 Codex、Claude Code、Google Antigravity 与 DeepSeek Harness。先核对可执行程序、登录和版本。DSH 需有 ACP 配置，Antigravity 可能经 CLI 或单独的服务接入。用的是 Codync 自己的 Bot 聊天和工作线程，原厂图形客户端的历史另查。

[群聊和单独求助](https://github.com/leepokai/Codync/blob/a252175b07bbd5a001b638ceffe3c8d6e4709ef4/README.md#L89-L94)有不同的返回路径。群里同时点几位，它们可以各写一份再由指定次序的成员汇总。一个 Bot 通过内置 team MCP 给另一个发请求，则会先拿到排队回执，对方通常在独立线程工作，答复可作为新一轮送回请求方。接收者沿用自己的目录和权限。[协作协议](https://github.com/leepokai/Codync/blob/a252175b07bbd5a001b638ceffe3c8d6e4709ef4/docs/features/bot-collaboration.md)写明默认不限制请求链跳数，另有对话轮数设置。要防反复互叫，设停止条件并检查入口是否覆盖。手机远程还要确认常开主机与中继路径。

**二开与试验**　Apache-2.0。优先做一个把 requestId、目标目录、最终回执配对的视图。让 B 无权读取 A 的沙盒文件，检查 A 收到的是权限受限的说明还是仅有 queued。补给脱敏片段再试，只收一轮结果。

## 知了 Desktop AI · 从正在看的东西发起任务

[目标平台和权限](https://github.com/eccstartup/desktop-ai/blob/bde228606b5fcaa5274239915b3cb464223aaf7a/README.md)值得先看。当前包要求 Apple Silicon Mac 与 macOS 26，自备模型连接，README 标出未做 Apple 公证。文字聊天可先跳过系统权限。直接读选区、看屏幕、收语音分属不同授权。适合常把浏览器、日志、文档里的材料转给助手的人。只打算接续 Codex、Claude Code、Antigravity、DSH 的某条旧聊天，不能由“可选模型”推定兼容。

[协作说明](https://github.com/eccstartup/desktop-ai/blob/bde228606b5fcaa5274239915b3cb464223aaf7a/docs/collaboration-missions.zh-CN.md)把任务分给不同身份。身份可有独立工作区和工具，但需要真正控制鼠标键盘的任务要轮流取得全局 UI 使用权。退出后的任务连续性也要检查。做自定义时，从 MIT 仓库的[权限状态代码](https://github.com/eccstartup/desktop-ai/blob/bde228606b5fcaa5274239915b3cb464223aaf7a/src/main/permissions.ts)和[扩展边界](https://github.com/eccstartup/desktop-ai/blob/bde228606b5fcaa5274239915b3cb464223aaf7a/docs/adr/0001-interoperable-context-boundaries.md)开始，优先保留手选文字到草稿这一步。

**试一下**　用两段虚构的报错，仅选中一段，要求助手提取最小复现，先不授权整屏访问。确认给模型的内容、目标工作区和停止入口。若必须多开权限才完成，重新比较复制粘贴的成本。

## RigLock · 给提交加验证条件

如果问题是交付时没人根据证据说能不能合并，先把现有的复现用例和 CI 规则写清，再看是否需要 [RigLock 的角色和验收配置](https://github.com/Wilson1030/RigLock/blob/ac9b28743950228f3f89a756fba7ee02553cca7b/README.md#L128-L152)。可只用确定性检查，也可按供应方数量分配实现与审查。单供应方时可区分不同任务调用，不能据此推断审查者有独立知识。主机表中给 Claude Code、Codex、Antigravity、DeepSeek 等的是规则文件或工作流入口。“DeepSeek”这一行不足以证明能连接已有 DSH Web 会话。

[Orca 插件](https://github.com/Wilson1030/RigLock/blob/ac9b28743950228f3f89a756fba7ee02553cca7b/plugins/orca-riglock/README.md)读取 RigLock 检查结果并展示，不能由装了状态栏推定已在远端仓库强制拦截。[默认安装与 CI 边界](https://github.com/Wilson1030/RigLock/blob/ac9b28743950228f3f89a756fba7ee02553cca7b/README.md#L365-L377)还要看仓库本身的配置。做展示可读检查返回的结构化状态，做拦截先查 [Git 检查实现](https://github.com/Wilson1030/RigLock/blob/ac9b28743950228f3f89a756fba7ee02553cca7b/riglock/harnesses/git_gate.py)，区分“未测到”和“通过”。[MIT 或 Apache-2.0 双许可](https://github.com/Wilson1030/RigLock/blob/ac9b28743950228f3f89a756fba7ee02553cca7b/LICENSE)。

**试一下**　隔离副本上保留一份已知错误和一份正确改动，另有一份缺验证文件。先用只读检查，分别记录放过了什么、挡错了什么、证据缺失能否被辨认。别在真实项目里直接改钩子。

## Magpie · 管请求走哪个模型、哪个可用账户

先用现有信息判断费用花在哪里。若只有一个够用的套餐，先统计一次合格交付花了几轮。若反复手切服务，[Magpie 的模型网关和路由组](https://github.com/yetone/magpie/blob/f7f7387efef31755507354011a6c0d541d3f25a4/README.zh-CN.md#L38-L86)可在符合条件的账户或模型之间切换，只有一路时没有备用。清单列有 Claude Code、Codex、Antigravity CLI、DeepSeek Harness。这里讨论的是请求配置，不能从路由成功推导原会话、工具权限或模型能力一起迁移。

这会增加一处能接触请求内容和账户信息的组件。先核对订阅方的使用条件、账户发现设置、备用服务以及哪些字段会发送到哪里。按仓库说明，提示词脱敏需主动开启。严格限定服务商或不许读登录信息时，先保留现有入口。MIT 仓库的[集成说明](https://github.com/yetone/magpie/blob/f7f7387efef31755507354011a6c0d541d3f25a4/docs/integrating.md)区分新增模型来源和网关中间件，前者接供应方，后者可处理请求响应，都不能想当然代管其他 App 的配置。

**试一下**　用不含业务资料的固定题，先指定一个允许的模型完成，再评估允许列表内的备选路径。记录实际命中的服务、验收结果、返工、费用和手动切换次数。若切到了未经同意的服务，直接淘汰。

## déjà vu · 找到旧对话里做决定的那一句

[项目说明](https://github.com/vshulcz/deja-vu/blob/5f81084cd34ac35168562f6eb342682e29500f62/README.md#L51-L61)提供本地会话索引、定位原文和交接包。只想搜索时，先看独立二进制的索引和查询能力，无须一开始就加自动回忆、远程同步或写入各客户端配置。语义检索为另一个选项。索引本身也保存信息，即便启用了部分脱敏也应限制可读取的项目和存放范围。

[兼容表](https://github.com/vshulcz/deja-vu/blob/5f81084cd34ac35168562f6eb342682e29500f62/README.md#L242-L264)单列了 Claude Code、Codex CLI、Antigravity、DeepSeek Harness。前三者标了 Resume 与 Handoff，DSH 这一行有 Handoff、没有原生 Resume，解析还涉及 zstd。即便能重新打开记录，也须核对活动进程和工作目录。做二开先看 [DSH 适配器](https://github.com/vshulcz/deja-vu/blob/5f81084cd34ac35168562f6eb342682e29500f62/docs/registry/deepseek.md)与 [Antigravity 插件](https://github.com/vshulcz/deja-vu/blob/5f81084cd34ac35168562f6eb342682e29500f62/antigravity-plugin/README.md)，优先取有来源的片段。主仓库为 MIT。新增适配前核对其数据格式和独立许可。

**试一下**　给 A 和 B 两个脱敏项目各留一句相反的约定，查询 A 的理由和原文位置。标出是否搜到了 B 的话、能否区分旧约定。仅返回一段像答案的摘要不能作证据。

## Mnemon · 让下一次任务继续用对规则

反复解释同一条项目约束时，先把有效规则和生效版本写进仓库。如果要跨工具继续维护，才看 [Mnemon 的记忆操作](https://github.com/mnemon-dev/mnemon/blob/a0dd75ae17781e9e05f3c7c147b9b868b5c2a773/README.md#L367-L419)。宿主模型选择记下、关联、检索哪些信息。Claude Code 与 Codex 有各自的[接入与钩子](https://github.com/mnemon-dev/mnemon/blob/a0dd75ae17781e9e05f3c7c147b9b868b5c2a773/README.md#L136-L156)，DSH 的[方案依赖独立的 dsh-mnemon 插件](https://github.com/mnemon-dev/mnemon/blob/a0dd75ae17781e9e05f3c7c147b9b868b5c2a773/README.md#L315-L341)。这次没有在[自动检测入口](https://github.com/mnemon-dev/mnemon/blob/a0dd75ae17781e9e05f3c7c147b9b868b5c2a773/internal/memory/setup/detect.go)核实 Antigravity 的同等适配。能解析某种旧记录也不说明能为每个新会话自动写入。

项目级安装不自动保证数据分库。先按进程指定[命名存储](https://github.com/mnemon-dev/mnemon/blob/a0dd75ae17781e9e05f3c7c147b9b868b5c2a773/README.md#L484-L496)并检查当前选用的库。若启用外部判断服务，再核对发出的文本。Apache-2.0。要二开，先看 [Codex 钩子生成](https://github.com/mnemon-dev/mnemon/blob/a0dd75ae17781e9e05f3c7c147b9b868b5c2a773/internal/memory/setup/codex.go)，让记忆带项目、版本、失效条件和原文出处，别把一切历史都当长期规定。

**试一下**　把项目 A 的退款时限从七天改到三天，项目 B 保留七天。新会话分别询问，并要求引用当前规则。两边答得相同、无法追到出处或删除后依然召回旧值，先撤回自动写入。
