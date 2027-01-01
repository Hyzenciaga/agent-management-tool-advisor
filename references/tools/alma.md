# Alma

[项目主页](https://github.com/yetone/alma) · 包版本 [0.4.3250](https://github.com/yetone/alma/blob/1cbd573bf4e6d80d50cabf693fad7a95ac470a6a/package.json) · [源码 1cbd573b](https://github.com/yetone/alma/tree/1cbd573bf4e6d80d50cabf693fad7a95ac470a6a) · [版本索引](../versions.md)

**适用需求**　已有 Herdr 服务，希望从手机用对话视图浏览终端里的工作并定位需要回应的面板。只要完成通知时先查 [Herdr](herdr.md) 的状态显示。

**接入与运行**　[Herdr 接入](https://github.com/yetone/alma/blob/1cbd573bf4e6d80d50cabf693fad7a95ac470a6a/website/docs-src/zh/features/herdr.md)可解析 Claude Code、Codex、Antigravity CLI 等记录，并可切回实时屏幕。[iPhone 入口](https://github.com/yetone/alma/blob/1cbd573bf4e6d80d50cabf693fad7a95ac470a6a/README.md)列为 TestFlight。需可连接、保持唤醒的执行主机。

**状态与交接**　Alma 自有模型会话与 Herdr 面板记录分别维护。定制显示可先查[当前 Agent 识别逻辑](https://github.com/yetone/alma/blob/1cbd573bf4e6d80d50cabf693fad7a95ac470a6a/server-go/internal/herdr/agent_current.go)，把状态和最后活动时间关联到来源面板。

**限制与取舍**　DSH 的结构化解析待验。读到记录不能证明可以接管原厂桌面聊天，也不能据此承诺代理审批。若无 Herdr 还需计算额外服务的维护成本。

**验证方法**　给两个同名项目的面板设置不同标记，仅一个等待输入。检查能否从手机定位、仅向正确面板回应。主机离线后，旧记录应能和实时状态区分。
