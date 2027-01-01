# Claude Desktop

参考版本 [v20.12914.0](https://claude.com/docs/cowork/changelog)。应用版本、内含的 Claude Code 版本和账号已开放的功能分开核对。出现「在桌面用 Claude」时，看任务操作和运行位置。

## 入口与运行位置

| 可观察线索 | 适用能力 | 选型边界 |
| --- | --- | --- |
| 在同一聊天里研究、读资料、制作文件 | [合并后的 Chat 与 Cowork](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude) 可在任务中查看进度、回答问题、调整或停止 | 纯云任务可在合盖后继续。依赖本地文件、应用或电脑操作的步骤需要桌面端保持打开和相应授权 |
| 仍有单独的 Cowork 模式 | 按[对应界面](https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile)确认可从哪些设备查看和继续任务 | 组织策略可能限制本机能力或让已有任务只读。跨端可见不保证本机步骤可执行 |
| Code 标签、Runs on、分支、工作树、代码差异 | [Code 项目会话](https://code.claude.com/docs/en/desktop) 可选择本地、云环境，或连接 SSH、WSL | 确认运行端的目录、环境和依赖。本地 Git 项目可选择工作树，未提交修改需核实实际位置 |

从外面访问 Mac mini 上的 Code 项目时，按[Claude Code 远程控制](claude-code.md)区分查看既有会话与允许远程新建任务。主机桌面端需保持打开并对指定目录启用相应能力。普通聊天的多端同步不能证明这些能力已经生效。

## 账号与用量

在 [Settings → Usage](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) 中查本周期已用量和剩余时间。同一订阅下 Claude 聊天、桌面与 Claude Code 共用限额。换到 Code 前先核实登录身份，避免把 API 计费混入订阅额度。

## 消息与上下文

- Chat 与 Cowork 支持在工作中补充要求。缺少可依赖的逐项队列顺序和跨会话自动回写证据。若步骤 B 必须等 A 通过，先检查 A 的文件，再单独发起 B。
- [项目记忆](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)与账号记忆可能共同影响回答，取决于设置。记住用户偏好、能读当前文件、能修改它是三种不同权限。引用最新有效的项目说明，并按本次任务范围筛选。
- Code 的 CLI 交接见 [Claude Code](claude-code.md)。核对登录方式和目标会话，避免把终端快捷键、消息时序或后台进程控制套到普通聊天。

## 接口、状态与审批

- 只需把需求交给编程助手时，传目标、获准共享的材料版本、限制、验收条件即可。若要在原 Chat 自动收回结果，必须有可定位此对话的接口、写回权与处理结果。当前依据未证实 Claude Agent SDK 可凭任意消费端 Chat ID 接手该对话。
- 审批跟随运行环境与操作。能在手机上看到记录或从聊天生成文件，不能据此确认有权批准另一台主机的终端命令。若这决定方案且入口不明，只问用户是在聊天中处理资料，还是在 Code 里打开项目。

## 验证

用独立测试文件夹，先核对目标入口能否读到仅存在于该目录的临时标记。若要求回原对话，再让第二端追加另一条标记，回原会话检查。若要求批准写入，单独验证拒绝后文件不变。三项分别记录。
