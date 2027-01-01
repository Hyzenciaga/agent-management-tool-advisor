# 多代理协作工具参考卡

截至 2027-01-01。根据官方资料与所链源码版本整理，默认分支可能领先已发布版本。下列验证步骤均为建议，本次只读资料，未安装或运行这些工具，未接入用户的编程或飞书账号。验证限授权的隔离测试环境，限制代码写入和外部副作用，不传真实聊天记录，保留必要的本地会话和测试消息。涉及终端投递时，先确认目标程序、会话与当前输入状态，遇到权限请求交还用户处理。

## Herdr ｜ 关掉窗口，让远端终端继续跑

**适合**手里有几台机器、喜欢直接接管终端的人。若想直接选两条旧桌面聊天互审，终端地址无法证明能恢复记录。

[内置启动表](https://github.com/herdrdev/herdr-app/blob/c42f0c057fad334580d554fe04acb6085ef35fcd/defaults/programs.json#L5-L16)列出 Claude Code、Codex 的 `codex --no-daemon`、Antigravity CLI 的 `agy` 和名为 DeepSeek Harness 的 `dsh-tui`。[官方 DSH 包](https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/apps/cli/package.json#L1-L16)导出的是 `dsh`，先核实本机有没有对应的 TUI。菜单图标不能证明能接入 DSH Web、桌面 Chat 或自动恢复历史。

[herdr-core 的代理指南](https://github.com/herdrdev/herdr-core/blob/f53993c9c2eda4a904127a93e0d3520fbdb53943/crates/herdr-core/src/SKILL.md#L10-L58)把运行中的终端分配到 `t7` 这样的地址。主代理用 `hc run --bg` 启动助手，也能向正在运行的终端发消息。助手用 `hc send` 把评语发回原地址，完成通知与实际评语分别核验。[状态依赖程序上报，子进程默认随父进程结束](https://github.com/herdrdev/herdr-core/blob/f53993c9c2eda4a904127a93e0d3520fbdb53943/README.md#L134-L162)。[关闭窗口会保留任务，关闭窗格会结束任务](https://github.com/herdrdev/herdr-app/blob/c42f0c057fad334580d554fe04acb6085ef35fcd/README.md#L58-L74)。[手机可经 SSH 接管](https://herdr.dev/mobile/)，执行端及 core 要在线。

**二开与验证**　[Apache-2.0](https://github.com/herdrdev/herdr-core/blob/f53993c9c2eda4a904127a93e0d3520fbdb53943/LICENSE)，先用 [`hc schema` 和 `hc connect`](https://github.com/herdrdev/herdr-core/blob/f53993c9c2eda4a904127a93e0d3520fbdb53943/docs/commands.md#L53-L66) 做客户端，维护成本集中在终端状态与投递时机。在空目录中用两个已登录的测试代理，给助手一道带随机编号的口算题，要求只用 `hc send` 回原地址。以父终端收到一次带来源、编号与正确答案的消息为准。仅见结束通知不算通过。

## Okena ｜ 从另一个代理追问正在运行的 Claude

**适合**把 Claude Code 当常驻审稿人，平时用 Codex 或手机发问的人。四端统一 Chat 尚待证实。

在 Unix 开启默认关闭的 [Claude Remote](https://github.com/contember/okena/blob/b01c7815967de93192776338fca4516aaa6e94db/docs/reference/claude-remote.md#L1-L41)，之后新建窗格启动 Claude，也可以指定旧会话 ID 恢复。Web 和手机有 Chat，桌面仍用终端。获准执行 Okena CLI 的代理能给目标 Claude 提问，再主动读增量回复。反向发给 Codex 可走[通用终端读写](https://github.com/contember/okena/blob/b01c7815967de93192776338fca4516aaa6e94db/docs/reference/remote.md#L155-L175)，是否可按消息读取回复仍待验证。[内置按 ID 恢复](https://github.com/contember/okena/blob/b01c7815967de93192776338fca4516aaa6e94db/crates/okena-agent-harnesses/src/lib.rs#L100-L151)覆盖 Codex 和 Claude，需[配置会话钩子，Codex 宜用 `--no-daemon`](https://github.com/contember/okena/blob/b01c7815967de93192776338fca4516aaa6e94db/docs/reference/agent-status.md#L555-L571)。Antigravity CLI、DSH 先按普通终端或自配钩子评估，专用 Chat 待证。[异地访问](https://github.com/contember/okena/blob/b01c7815967de93192776338fca4516aaa6e94db/docs/reference/remote.md#L5-L23)需要主机在线、隧道和配对。

**二开与验证**　[MIT](https://github.com/contember/okena/blob/b01c7815967de93192776338fca4516aaa6e94db/LICENSE)。可接 [`/v1/claude/terminals/{id}` 的 prompt 和 transcript](https://github.com/contember/okena/blob/b01c7815967de93192776338fca4516aaa6e94db/docs/reference/claude-remote.md#L143-L150)，留意[通道退回终端时可能重复投递](https://github.com/contember/okena/blob/b01c7815967de93192776338fca4516aaa6e94db/docs/reference/claude-remote.md#L199-L224)。记下测试会话 ID 和日志游标，让 Codex 用 [`okena claude prompt <term> --session <id> <题目>` 和 `okena claude log <term> --cursor <c>`](https://github.com/contember/okena/blob/b01c7815967de93192776338fca4516aaa6e94db/crates/okena-cli/src/skill.md#L73-L93) 提一道口算题并取答。原会话出现一次问答、Codex 复述正确才通过，显示 `queued` 只能算排队。

## Codex Host ｜ 让两条已有会话直接互审

**适合**要让不同工具里的老搭档继续追问、保留各自上下文的人。不能把任意外部桌面窗口当作已经接入的会话。

[用 `#` 委派](https://github.com/BytePioneer-AI/codex-host/blob/7075e3f1b22f77eac63694a1837e006bed43d452/apps/wiki/docs/agents/delegation.md#L30-L48)会新建真实子会话，完成后主会话获通知并读取结果。要保留原搭档，可在[群聊](https://github.com/BytePioneer-AI/codex-host/blob/7075e3f1b22f77eac63694a1837e006bed43d452/docs/architecture/multi-harness-group-chat.md#L3-L22)绑定已有的主机与线程 ID，让成员互相 @ 唤醒。旧私聊不会自动变成群历史。引用旧对话只证明能取上下文，需看到对方原线程产生新一轮回复才算互审。

[原生导入规则](https://github.com/BytePioneer-AI/codex-host/blob/7075e3f1b22f77eac63694a1837e006bed43d452/docs/architecture/harness-session-import.md#L5-L14)区分四条路径。官方 Codex 线程无需导入，Claude Code 可导入，Antigravity CLI 可在 Host 内对话，外部原生历史明确未接入。DSH 用本机由 Host 托管的 Web，需通过 V4 协议校验，[委派凭据桥接](https://github.com/BytePioneer-AI/codex-host/blob/7075e3f1b22f77eac63694a1837e006bed43d452/docs/harnesses/deepseek/dsh-version-validation.md#L67-L69)另要求至少 `0.2.2-rc.5`。[手机可扫码连接](https://github.com/BytePioneer-AI/codex-host/blob/7075e3f1b22f77eac63694a1837e006bed43d452/README.md#L216-L219)，执行主机要在线并登录所需工具。

**二开与验证**　[LGPL-3.0](https://github.com/BytePioneer-AI/codex-host/blob/7075e3f1b22f77eac63694a1837e006bed43d452/LICENSE)。先用 [`codexhost thread` 的 `send`、`wait`、`read` 子命令](https://github.com/BytePioneer-AI/codex-host/blob/7075e3f1b22f77eac63694a1837e006bed43d452/apps/wiki/docs/platform/cli.md#L18-L22)，自行改[群唤醒逻辑](https://github.com/BytePioneer-AI/codex-host/blob/7075e3f1b22f77eac63694a1837e006bed43d452/packages/host-runtime/src/group-wakes.ts)要处理跨机身份与去重。把两条无敏感内容的空闲测试线程加入普通群，让 A 提出一条错算式并 @B，B 纠错并 @A，A 总结即停。核验原来两个 ID 都新增轮次且无新子线程。

## Multica ｜ 让代理在同一张任务卡上互审

**适合**团队按任务分工、需要留下审核记录的人。个人只想把几个终端并排放好，维护看板和执行机器的成本偏高。人可在[网页端](https://github.com/multica-ai/multica/blob/394e6357c370366103cc6766943c1355532644f7/README.md#L151-L155)接着看，[执行机离线时任务排队](https://github.com/multica-ai/multica/blob/394e6357c370366103cc6766943c1355532644f7/apps/docs/content/docs/mentioning-agents.zh.mdx#L34-L37)。

[Chat 是个人与一个代理的独立对话](https://github.com/multica-ai/multica/blob/394e6357c370366103cc6766943c1355532644f7/apps/docs/content/docs/chat.zh.mdx#L10-L14)。互审放在[任务评论](https://github.com/multica-ai/multica/blob/394e6357c370366103cc6766943c1355532644f7/apps/docs/content/docs/mentioning-agents.zh.mdx#L101-L111)里，A 可 @B，B 也能 @A，需要写清何时结束。Codex、Claude Code、Antigravity CLI、DSH 都列入[会话恢复表](https://multica.ai/docs/zh/providers)。同一任务会尝试恢复可访问的原会话，失败可新开。前三种可按版本和环境在运行中插话，DSH 走后续轮次。Antigravity 插话还要求非 Windows 运行时、受管目录或满足条件的 worktree。

**DSH 的前提**　只装 `dsh` 不够。[自托管安装说明](https://github.com/multica-ai/multica/blob/394e6357c370366103cc6766943c1355532644f7/apps/docs/content/docs/install-agent-runtime.zh.mdx#L130-L139)要求专用 profile。[配套桥接包](https://github.com/multica-ai/dsh-multica-runtime/blob/b0e5075170b0e4328e962bd3536b24c291651ca5/package.json#L32-L35)声明 `>=0.2.2-rc.1 <0.3.0`，不能承诺接上 0.4.x。已有配置先用 [`dsh --profile multica --probe`](https://github.com/multica-ai/dsh-multica-runtime/blob/b0e5075170b0e4328e962bd3536b24c291651ca5/README.md#L40-L49) 核验协议版本 1。

**二开与验证**　可查 [Go 适配器 `dsh.go`](https://github.com/multica-ai/multica/blob/394e6357c370366103cc6766943c1355532644f7/server/pkg/agent/dsh.go#L32-L67)。[许可](https://github.com/multica-ai/multica/blob/394e6357c370366103cc6766943c1355532644f7/LICENSE#L24-L56)允许组织内部使用，对外托管和改品牌另有限制。[任务通常继承守护进程用户权限并自动应答审批](https://multica.ai/docs/zh/security-model)。用独立低权限账号和空测试项目，执行端保持在线。让 A 发一条错误算式并 @B，B 评论纠错并 @A，A 确认即止。验收同一任务的评论、运行记录与停止条件。

## Larkline ｜ 自建飞书入口，离开电脑后继续追问

**适合**愿意让主机保持在线、用飞书派活审批的人。双代理自动互审待证。

[PersonalAgent 长连接](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/README.zh.md#L18-L47)把消息送到本机已登录的 CLI，结果流式回卡。[驱动表](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-kernel/src/provider_catalog.rs#L1181-L1254)列出原生 Claude Code、Codex 和 Antigravity CLI 的 `agy acp --process-per-session`。DSH 可按[自定义 ACP](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/README.zh.md#L95-L119) 试配 [`dsh --profile acp`](https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/packages/acp/acp/README.zh.md#L64-L84)，DSH 只恢复非活跃会话，不回放旧消息，本次未联调。

[私聊和普通群按聊天 ID 绑定](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-core/src/chat/scope.rs#L3-L23)，有话题 ID 才分开。群聊默认要 @ 机器人，审批卡默认仅本轮发起人可操作。[`/new` 会在飞书建群](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-lark/src/chat_provisioner.rs#L84-L147)，需核对 `im:chat`。[`/resume use` 会中断该群或话题的当前运行](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-core/src/commands/session/resume.rs#L18-L44)，再绑定代理、目录与会话。

**二开与验证**　[MIT](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/LICENSE)，可改 [ACP 驱动](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-agent/src/acp/driver.rs#L641-L692)。显式设置 [`allowedUsers`](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-core/src/policy/rules.rs#L35-L55) 和 [`admins`](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-core/src/chat/owner.rs#L133-L150)，后者为空时名单用户可能获得管理权限。未配权限及旧沙箱时，[Codex 和 Claude 回退到 full](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-kernel/src/domain/permission.rs#L6-L30)。把 `permissions` 的 `defaultAccess` 和 `maxAccess` 设为 `read-only`，跑 [`larkline run --dry-run`](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/README.zh.md#L121-L127)。它只验配置。获准后仅在自用测试私聊核对 `/status`、随机编号追问及同一会话回卡，不建群。

### 两位同事要在同一个飞书群各自发任务

**各自私聊，或使用带不同 `thread_id` 的话题。** 同群署名不能隔离会话。

**收消息。** 应用机器人须已入群并订阅 [`im.message.receive_v1`](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1)。只有群聊提及权限时，只能收到相应的提及消息。免 @ 还需[读取群消息的权限 `im:message.group_msg`](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/guide/faq) 和 `access.requireMentionInGroup=false`，不能假设扫码后已有授权。[普通消息入口](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-core/src/policy/rules.rs#L24-L69)默认要求 @，非空 `allowedUsers` 按发送者过滤，未按 `allowedChats` 或 `chatRequireMention` 逐群过滤。保留 @，显式设置非空 [`admins`](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-core/src/chat/owner.rs#L133-L150)，否则白名单用户可能获得管理命令权限。

**谁能批。** [无话题 ID 时](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-core/src/chat/scope.rs#L9-L23)，同群共用目录、会话和队列。[600 毫秒内的消息可能合批](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-core/src/chat/mod.rs#L8-L16)，[首条发送者](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-core/src/chat/queue.rs#L253-L264)负责审批。回调核对[范围、动作令牌及回调附带的群 ID](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-core/src/chat/card_actions.rs#L101-L128)，再核对[点击人、运行、请求和选项](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-core/src/chat/card_actions.rs#L226-L269)。管理员不能替批，[过期或重复点击不放行](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-core/src/permissions/mod.rs#L11-L18)。

**逐次写入。** 卡片只接工具实际发出的请求。[Codex 为 full 时用 exec，Claude 在绕过审批模式下也不会走询问通道](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-kernel/src/domain/permission.rs#L259-L276)。未配置新权限或旧沙箱时[回退 full，workspace 下 Claude 默认接受编辑](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-kernel/src/domain/permission.rs#L20-L30)，Codex 的 [on-request](https://github.com/luozhouyang/larkline/blob/252c4a71244a758d7a4310c5f828ce463142cc92/crates/larkline-agent/src/codex_app_server.rs#L32-L34) 也不保证逐写询问。若每次落盘都要批准，用隔离只读环境生成差异，人审后另行应用。

**离线模拟建议。** 甲乙相隔 200 毫秒发言，同群合批后乙应不能代批。换两个话题，会话和审批应独立。未实测。

## Orchbee ｜ 让运行中的代理互相写消息

**适合**愿意保留各家原生终端，又要代理之间直接追问的人。如果期待每种工具都能切换为统一 Chat、导入桌面历史，需要先确认具体工具。

[桌面、TUI 和命令行可接入同一后台会话](https://github.com/i-need-token/orchbee/blob/408fc74950269f2ef0415a4bb7097776cc520dfd/README.zh-CN.md#L27-L58)。Codex、Claude Code、Antigravity CLI 都能启动，但把终端切换为带文件变更和审批的对话视图，目前只明确支持 Antigravity CLI。关闭窗口后进程可保留，[可用 SSH 接其他机器](https://github.com/i-need-token/orchbee/blob/408fc74950269f2ef0415a4bb7097776cc520dfd/README.zh-CN.md#L122-L130)，执行端仍须在线。DSH 在这版[内置识别清单](https://github.com/i-need-token/orchbee/tree/408fc74950269f2ef0415a4bb7097776cc520dfd/apps/orchbee-server/resources/agent-detection)中未见专项配置，先按普通终端验证启动，消息识别与回传需另测。

[代理指南](https://github.com/i-need-token/orchbee/blob/408fc74950269f2ef0415a4bb7097776cc520dfd/apps/orchbee/docs/cli-agent-skill.zh-CN.md#L50-L86)区分新开和续聊。`orchbee agent start` 新开，`agent send` 可按句柄发给已运行的伙伴。由代理发起才会带[发送者和回信方式](https://github.com/i-need-token/orchbee/blob/408fc74950269f2ef0415a4bb7097776cc520dfd/apps/orchbee/src/cli/agent_send.rs#L1-L3)。`agent wait` 对自己启动的上述三种工具能读到完整的最后一次回答，其他场景可能只得到末尾几行。接回后台终端不能证明能还原已结束的厂商聊天。

**二开与验证**　[MIT](https://github.com/i-need-token/orchbee/blob/408fc74950269f2ef0415a4bb7097776cc520dfd/LICENSE)。先接 CLI 的 JSON，按需改 [`agent_wait.rs`](https://github.com/i-need-token/orchbee/blob/408fc74950269f2ef0415a4bb7097776cc520dfd/apps/orchbee/src/cli/agent_wait.rs)，维护终端识别与超时处理。让测试代理 A 在空目录启动 B，A 先问“7 加上待补数字是多少”，B 用 `agent send` 追问，A 答“5”，B 回报 12。设置有限等待时间，核对双方句柄、最终答案和回信次数。超时先读屏，不重复派发。
