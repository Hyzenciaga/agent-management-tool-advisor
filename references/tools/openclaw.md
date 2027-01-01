# OpenClaw

[项目主页](https://github.com/openclaw/openclaw) · 参考版本 [v2026.12.26](https://github.com/openclaw/openclaw/releases/tag/v2026.12.26) · [源码 e2d28ec6](https://github.com/openclaw/openclaw/tree/e2d28ec6151213ac85e13394425adc7414bca713) · [版本索引](../versions.md)

**适用需求**　通过消息网关连接多个频道，并按群、话题或发送者分配上下文。若只想把一个飞书入口接到开发机，另比较 [Larkline](larkline.md)。

**接入与运行**　[飞书渠道](https://docs.openclaw.ai/channels/feishu)需要确认私聊或群消息的[触发权限](https://github.com/openclaw/openclaw/blob/e2d28ec6151213ac85e13394425adc7414bca713/docs/channels/feishu/access-control.md)。另查[原生 Codex 插件和外部 ACP](https://github.com/openclaw/openclaw/blob/e2d28ec6151213ac85e13394425adc7414bca713/docs/tools/acp-agents.md) 的配置、允许清单、执行账号及审批路径。

**状态与交接**　[groupSessionScope](https://github.com/openclaw/openclaw/blob/e2d28ec6151213ac85e13394425adc7414bca713/docs/channels/feishu/advanced-configuration.md) 决定路由。`group_topic` 按话题区分，缺话题时回落到群。`group_topic_sender` 按话题和发言人区分，无话题时回落到群与发言人的组合。仅按群内个人区分可考虑 `group_sender`。

**限制与取舍**　回复显示在同一话题、对话分开、执行权限分离是三个独立条件。若要求用户之间不能访问彼此文件，还需在执行端隔离。外部适配器支持某个工具无法证明每个频道都能使用它。

**审批范围**　[命令审批转发](https://github.com/openclaw/openclaw/blob/e2d28ec6151213ac85e13394425adc7414bca713/docs/tools/exec-approvals.md)可把请求发到指定会话或目标，再按待处理请求 ID 作决定。现有飞书资料未证实每次批准都绑定原发起人，且命令审批不覆盖所有文件写入路径。若要求同群成员不能代批，标为待验。先限定只读，直到执行端能校验请求、操作、用户与身份。

**验证方法**　同群两人分别在两个话题和无话题消息中使用不同测试标识。逐项验证会话归属、回复位置、未授权用户能否触发，以及失败信息回到哪里。再模拟两人交叉批准、重复批准和过期请求，三者均不得产生写入。获准的本人操作只执行一次。
