# OpenCode

[项目主页](https://github.com/anomalyco/opencode) · 参考版本 [v2.7.0](https://github.com/anomalyco/opencode/releases/tag/v2.7.0) · [产品文档](https://opencode.ai/docs/agents/) · [版本索引](../versions.md)

**适用需求**　在一个开发项目里复用具有限定权限的实现、计划或审查角色。单次读一份脱敏差异时可直接使用现有只读会话。

**接入与运行**　[项目角色](https://opencode.ai/docs/agents/)可放在 `.opencode/agents/reviewer.md`，由主助手按任务调用。设为不能编辑、不能执行 shell 后，需要提供它获准读取的差异和测试报告。

**状态与交接**　使用 [`opencode acp`](https://opencode.ai/docs/cli/acp/) 时，外部编辑器作为客户端启动 OpenCode。模型登录、项目规则和上下文由相应进程负责。外部原厂客户端的会话与插件不会仅凭同一模型名称出现。

**限制与取舍**　[V2 权限规则](https://opencode.ai/docs/permissions/)以后匹配的条目为准，核对加载顺序与角色最终配置。若只允许看指定文本，使用仅含这些材料的独立上下文并拒绝额外工具。权限规则无法移除已提供的内容。角色分离不保证满足独立审查的身份要求。

**验证方法**　给出一份带已知边界错误的脱敏差异。应能指出位置与反例。另查额外测试文件、写入、shell 与外部工具是否确实受限，任何一项超出范围就退回独立无工具会话。
