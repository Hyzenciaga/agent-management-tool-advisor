# Google Antigravity

参考版本为 App [v2.43.1](https://antigravity.google/docs/changelog/) 和 CLI [v1.6.7](https://antigravity.google/docs/changelog/?tab=cli)。[App、独立 IDE、编辑器扩展和 CLI](https://antigravity.google/docs/features/) 分别记录会话来源。

## 入口与运行位置

| 需求 | 原生路径 | 硬条件或限制 |
| --- | --- | --- |
| 在同一项目继续 | App 的 Project 可关联多个目录。CLI 在目标目录运行 `agy`，或指定 `--project`。用 [`/resume`](https://antigravity.google/docs/cli/commands/resume/) 或 `agy --conversation ID` 恢复 | `/resume` 的 Other 可导入 App 历史、上下文和工具轨迹。导入生成副本，不能据此承诺原窗口同步 |
| 断开终端后继续 | [`agy agentview`](https://antigravity.google/docs/cli/agent-view/) 管理共享服务中的 CLI 会话，`/detach` 后再连接 | 核对服务、进程和主机是否仍在线 |
| 手机或浏览器操作本机 | [Remote Control](https://antigravity.google/docs/remote-control/) 连接已启用的 App 或 CLI，受账号和组织策略限制 | `/remote-control` 随原 CLI 实例退出而结束。`agy remote-control start` 注册后台实例，仍需主机开机，不能假定接入之前的交互进程 |
| 本机关机后执行 | [Remote Agents](https://antigravity.google/docs/remote-agents/) 在托管环境运行 | 确认项目可进入云端，依赖和未提交材料可从该环境取得 |

### 常开主机

[Remote Control](https://antigravity.google/docs/remote-control/) 允许笔记本浏览器和移动端连接主机上的 App 或 CLI。App 可查看会话和产物、启动任务。交互 CLI 的远程界面能显示工具执行和差异、回应确认或追问。需要长期可用的独立执行入口时再评估后台实例。外出前核对两端选中的主机、项目和会话，避免误连托管环境。

## 账号与用量

在 CLI 用 [`/usage` 或 `agy usage`](https://antigravity.google/docs/cli/commands/usage/) 看模型额度和重置时间。支持的 ACP 编辑器可在对话里发 `/usage`。Gemini API key 登录不支持 `agy usage`，要在对应的 Google AI Studio 账号查用量。

## 消息与上下文

- [Queued Messages](https://antigravity.google/docs/settings/) 默认 Queue 等当前轮结束。Send Immediately 将消息交到当前轮，在当前步骤完成后读取。Alt+M 可临时反选。需要先验证结果再决定的后续任务，应在检查后发起。
- [子代理](https://antigravity.google/docs/subagents/)有独立上下文，继承父任务目录权限和沙箱设置。`/swarm` 可用于多方协同。需要隔离写入时另分工作目录，不能只依靠上下文分离。
- [Python SDK](https://antigravity.google/docs/sdk/overview/) 的 [Conversation 和上下文压缩](https://antigravity.google/docs/sdk/sessions/)适合嵌入自有流程。把必须保留的范围和验收要求写入有版本的文件，不依赖所有旧消息仍处于模型上下文。

## 接口、状态与审批

- [`agy -p "任务" --output-format json`](https://antigravity.google/docs/cli/headless/) 返回 `conversation_id`，用 `--conversation ID` 继续。持久进程多轮输入需要同时指定 `--input-format stream-json` 和 `--output-format stream-json`。逐轮读取 `result`，检查标准错误、拒绝记录和产物。动作被拒时进程仍可能返回 0。
- 编辑器通过 [`agy acp`](https://antigravity.google/docs/ide/extensions/acp/) 驱动 Antigravity。ACP 可列出 CLI 会话及受支持的旧 ACP 扩展记录。直接加载、恢复或分叉 App 或独立 IDE 的会话 ID 会得到 `-32002`。这条路径无法满足「原 App 活跃会话直接接话」。

## 验证

若要求接手原任务，在第二端新增一条消息，核对原窗口、会话标识、工作目录和新增记录。若只想复用上下文，验证导入后能引用指定依据即可。无人值守流程另模拟一次缺少批准，确保后续发布步骤没有启动。
