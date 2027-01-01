# 按任务需求定位工具

先在[原生入口](runtime.md)确认现有能力。只查与剩余需求相关的行，按选项的实际差异选择详情。涉及指定开发环境时再核对[接入方式](compatibility.md)。下表列出可调查的路径，各项仍受对应版本、主机、登录和权限约束。

## 多项目与工作台

| 需要完成的操作 | 先查现有做法 | 有缺口时按条件选择 |
| --- | --- | --- |
| 找到正确的项目窗口 | 目录、分支、任务标题与快捷键 | 要固定窗格布局用 [kitty](tools/kitty.md)。需要在编辑器里定位代码、使用外部 Agent 面板看 [Zed](tools/zed.md) |
| SSH 掉线后接回任务 | 检查原进程与主机是否仍在线 | 仅终端保活看 [tmux](tools/tmux.md)。多机终端状态和定向投递看 [Herdr](tools/herdr.md) |
| 集中定位待输入的任务 | 现有客户端的状态和通知 | 多终端状态看 [Herdr](tools/herdr.md)。终端与 Chat 切换看 [Orca](tools/orca.md)。多分屏、差异与审批看 [Kettu](tools/kettu.md) |
| 并行开发且不互相覆盖 | 拆工作树、测试数据与端口，限制写入 | 任务派发与完成事件看 [Orca](tools/orca.md)。跨设备线程看 [T3 Code](tools/t3-code.md)。本机桌面优先且愿自行维护看 [Workmoor](tools/workmoor.md) |
| 导入旧 CLI 记录继续工作 | 按原生会话 ID 恢复 | 按项目批量导入看 [T3 Code](tools/t3-code.md) 或 [Workmoor](tools/workmoor.md)。要保留运行中终端先查 [Orca](tools/orca.md) 的具体菜单行为 |

## 常开主机、笔记本与手机远控

先按[远程访问](remote-access.md)确认任务在哪台机器上跑、笔记本和手机各能做什么。若用户只说「关电脑」，区分外出笔记本与实际执行主机。

| 需要完成的操作 | 先查现有做法 | 有缺口时按条件选择 |
| --- | --- | --- |
| Mac mini 常驻，笔记本外出工作，手机随时遥控 | 先核对主力 ADE 的原生远控，手机能否脱离笔记本单独连接 | 多项目和终端看 [Orca](tools/orca.md)。集中对话及推送看 [T3 Code](tools/t3-code.md)。笔记本 SSH 和手机另连同一服务看 [Paseo](tools/paseo.md) |
| 手机查看差异、答复、审批或新开任务 | 分别验证主动查看、后台通知、实际批准权与发起新任务的权限 | 差异与审批看 [Kettu](tools/kettu.md)。终端操作看 [Herdr](tools/herdr.md)。已有 Herdr 要图形对话看 [Alma](tools/alma.md) |
| 从飞书或其他聊天入口派发 | 先核资料允许进入的渠道、触发人和执行账号 | 飞书直连开发机看 [Larkline](tools/larkline.md)。按频道、话题和发言人分配上下文看 [OpenClaw](tools/openclaw.md)。跨端复用个人步骤看 [Hermes Agent](tools/hermes-agent.md) |
| 原执行主机也要关机，任务仍要继续 | 先确认是否有另一台获准且能取得材料的主机或云环境 | 没有可运行环境时停止。换一个远程客户端无法维持已关机主机上的进程 |
| 从桌面选区发起分析 | 手动复制目标片段，限制内容范围 | 高度依赖 Mac 选区、语音或屏幕输入时看 [知了 Desktop AI](tools/zhiliao.md) 的平台和权限要求 |

## 协作、调度与验收

| 需要完成的操作 | 先查现有做法 | 有缺口时按条件选择 |
| --- | --- | --- |
| 请另一执行者只读评审一次 | 先核对双方材料版本，查原生子代理、插件或脱敏差异 | 固定项目角色看 [OpenCode](tools/opencode.md)。脚本统一提交多款 CLI 看 [acpx](tools/acpx.md) |
| 给正在运行的伙伴追加问题 | 核对原生跨会话功能和目标标识 | 指定 Claude Code 并读取增量看 [Okena](tools/okena.md)。按终端句柄互发看 [Orchbee](tools/orchbee.md)。给同一后台服务的 Agent 追问看 [Paseo](tools/paseo.md) |
| 保留各自上下文并自动交回应答 | 区分新建子任务、唤醒已有会话和仅传消息 | 已有线程绑定看 [Codex Host](tools/codex-host.md)。常驻 Bot 请求与答复看 [Codync](tools/codync.md)。受管任务完成回报看 [Orca](tools/orca.md) |
| 按负责人推进工单、保留复核记录 | 已有工单系统和人工验收是否够用 | 按任务分派给运行器看 [Multica](tools/multica.md)。要求验收证据先看已有 CI，再对照 [RigLock](tools/riglock.md) |

## 多订阅与计费

| 需要完成的操作 | 先查现有做法 | 有缺口时按条件选择 |
| --- | --- | --- |
| 沿用已经付费的订阅 | 先核对工具调用的是已登录的原生客户端，还是需要另填 API 密钥。核实当前账号、套餐和实际扣费方 | 用[接入方式对照](compatibility.md)定位工具，再查对应开发环境的「账号与用量」。支持同名模型不能证明可以复用订阅。计费方式不明时，保留原入口 |
| 只查看剩余额度 | [Codex](ade/codex.md) 用 `/status` 或 Usage，[Claude Code](ade/claude-code.md) 和 [Antigravity](ade/antigravity.md) 用 `/usage`，先核对登录方式 | 已在用多 Bot 时可查 [Codync](tools/codync.md) 的账号额度覆盖 |
| 在多个账号或模型之间切换请求 | 确认每条路径允许的认证方式、计费和数据范围 | 仅在服务方允许且可接受中间服务时评估 [Magpie](tools/magpie.md)，核对备用路径实际使用的账号 |

## 上下文与记忆

| 需要完成的操作 | 先查现有做法 | 有缺口时按条件选择 |
| --- | --- | --- |
| 找历史决定的原始出处 | 项目决策记录或原客户端搜索 | 多端本地索引与交接包看 [déjà vu](tools/deja-vu.md)。先确认哪些数据可被索引 |
| 跨会话保留有效规则或步骤 | 项目约定、版本化脚本和测试 | 跨客户端管理记忆看 [Mnemon](tools/mnemon.md)。个人多端入口、长期偏好和重复步骤看 [Hermes Agent](tools/hermes-agent.md) |

候选过多时，用[选型方法](selection.md)先排除硬条件冲突，再选择一次能区分剩余方案的验证。跨产品自动回传或二开见[集成与验收](recipes.md)。
