# T3 Code

[项目主页](https://github.com/pingdotgg/t3code) · 参考版本 [v0.1.18](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18) · [源码 9ed15ebc](https://github.com/pingdotgg/t3code/tree/9ed15ebc47d9f639541004bb7aa436b7636d6439) · [版本索引](../versions.md)

**适用需求**　在桌面、浏览器或手机管理同一在线主机的项目、对话与审批。适用于愿意在工作台内继续任务，并接受按范围导入历史的用户。

**接入与运行**　[T3 Connect、私网配对和桌面 SSH](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/docs/user/remote-access.md) 的入口不同。主机需在线、运行服务并具备对应授权。内置 Codex、Claude Code、Antigravity 对话。DSH 用[通用 ACP](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/docs/user/providers-acp.md) 配置 `dsh --profile acp`，历史回放另验。

**状态与交接**　[项目导入](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/docs/user/install.md#L91-L95)覆盖近 30 天活跃的 Claude Code、Codex 和 Pi，保留首问和近期消息，略过附件及工具活动。[源码上限](https://github.com/pingdotgg/t3code/blob/v0.1.18/apps/server/src/project/AgentSessionScanner.ts#L94-L103)为 200 条消息，[导入器](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/apps/server/src/project/AgentSessionImporter.ts#L284-L311)保留恢复标识。[发布版说明](https://github.com/pingdotgg/t3code/blob/v0.1.18/docs/user/install.md)与实际安装代码的限制可能不同。[中途换执行器](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/docs/user/composer.md#L59-L61)会创建新的底层会话。

[内部委派](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/docs/user/subagents.md)可跨模型。独立工作树不带本地未提交改动，关联的另一台机器还可能从远端默认分支开始。供应商原生子代理在此只读。[外部 MCP](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/docs/user/outside-agents.md) 中，已有任务先查 `t3_thread_list` 并按目标 ID 用 `t3_thread_read` 检查。只有新建时才用 `t3_thread_launch`，附唯一 `clientRequestId`。回执丢失时，在相同环境和会话按原请求 ID 查询后再决定是否重试。`t3_thread_wait` 或 `t3_thread_read` 用于获取结果。[事件订阅](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/apps/server/src/mcp/McpHttpServer.ts#L2225-L2247)可走轮询、流或 webhook。外部 Agent 不会因此自动唤醒，必须另核接收端和写回接口。

**限制与取舍**　MCP 授权覆盖环境，项目 ID 只选目标。需要硬性隔离时核对执行端权限。主机关机、必须完整迁移所有附件或要求切换后仍是同一原生会话时，这条路径不满足。二开核对[MIT 许可与品牌条款](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/README.md#L73-L88)及[驱动生命周期](https://github.com/pingdotgg/t3code/blob/9ed15ebc47d9f639541004bb7aa436b7636d6439/docs/internals/03_providers.md)。

**验证方法**　用一条依赖附件的测试对话和一个仅在本地存在的未提交改动。分别检查导入线程和委派工作树能看到哪些内容，再从手机拒绝一次无害操作，核对主机结果。
