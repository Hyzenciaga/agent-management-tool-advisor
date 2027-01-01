# Magpie

[项目主页](https://github.com/yetone/magpie) · 参考版本 [v0.1.8189](https://github.com/yetone/magpie/releases/tag/v0.1.8189) · [源码 f7f7387e](https://github.com/yetone/magpie/tree/f7f7387efef31755507354011a6c0d541d3f25a4) · [版本索引](../versions.md)

**适用需求**　需要在允许使用的服务之间路由模型请求、减少手动换源。只查看用量时先用服务方的账单或已有客户端的额度视图。

**接入与运行**　[模型网关和路由组](https://github.com/yetone/magpie/blob/f7f7387efef31755507354011a6c0d541d3f25a4/README.zh-CN.md#L38-L86)列出 Claude Code、Codex、Antigravity CLI 和 DSH 等适配。核对实际调用入口可否指向网关、服务方允许的认证方式和计费项目。只有一路且无可用备用时无法切换。

**状态与交接**　路由针对模型请求。成功返回后仍要检查实际命中的服务、工具调用、上下文限制、计费归属以及失败时的备用路径。原生会话、审批身份和订阅权益不能据此推定已迁移。

**限制与取舍**　网关能接触请求及认证相关信息，项目说明中的提示词脱敏默认关闭。若组织不允许中间服务或备选服务商，排除相应路径。扩展时按[集成说明](https://github.com/yetone/magpie/blob/f7f7387efef31755507354011a6c0d541d3f25a4/docs/integrating.md)区分新增模型来源与网关中间件。

**验证方法**　用无业务内容的固定任务测试主路径和授权范围内的故障回退。记录服务、验收结果、重试、费用与切换次数。命中未授权服务或无法确认账单时，不推荐用于正式项目。
