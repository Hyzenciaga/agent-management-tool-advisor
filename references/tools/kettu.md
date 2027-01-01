# Kettu

[项目主页](https://github.com/KettuAI/Kettu) · 参考版本 [v0.2.4](https://github.com/KettuAI/Kettu/releases/tag/v0.2.4) · [源码 6073550c](https://github.com/KettuAI/Kettu/tree/6073550c93e2ba4f1b87ed13b4b4338a9f74642b) · [版本索引](../versions.md)

**适用需求**　希望在分屏中同时查看多个项目的差异、处理审批，并为重复任务配置流程和人工检查点。

**接入与运行**　[工作台](https://github.com/KettuAI/Kettu/blob/6073550c93e2ba4f1b87ed13b4b4338a9f74642b/README.md#L123-L203)提供最多九个分屏、Git 工作树、移动与网页客户端。Codex 和 Claude Code 有具名集成。[Antigravity](https://github.com/KettuAI/Kettu/blob/6073550c93e2ba4f1b87ed13b4b4338a9f74642b/src/agent-host/agents/antigravity.ts) 通过 `agy acp`，[DSH](https://github.com/KettuAI/Kettu/blob/6073550c93e2ba4f1b87ed13b4b4338a9f74642b/src/agent-host/agents/deepseek.ts) 通过 `dsh --profile sdk`，使用受包版本约束的副本。当前适配定义要求 Node `>=24.22.3`，须核实预发布版是否匹配。

**手机入口**　[客户端和配对说明](https://github.com/KettuAI/Kettu/blob/6073550c93e2ba4f1b87ed13b4b4338a9f74642b/README.md)列出移动端及网页端的差异审批、回答问题和启动任务。可按设备和网络条件核对局域网、Tailscale、SSH 或自托管中继。该版 iOS 入口为 TestFlight。配对设备可能有终端权限，要求仅接收通知时先核对授权范围。

**状态与交接**　任务、工作树、文件差异和审批应指向同一份改动。只做待办视图可先核对[插件 API](https://github.com/KettuAI/Kettu/blob/6073550c93e2ba4f1b87ed13b4b4338a9f74642b/packages/plugin-api/README.md) 的 `sessions.list` 与所需权限。能新建任务无法证明能恢复原 App 正在运行的会话。

**限制与取舍**　仅需整理窗格时先查现有终端。必须沿用特定 DSH 可执行文件时，先验证受管副本能否满足要求。复用代码前分别核对插件包、[主程序 AGPL-3.0 许可](https://github.com/KettuAI/Kettu/blob/6073550c93e2ba4f1b87ed13b4b4338a9f74642b/LICENSE)及 [affectUI 等附加条款](https://github.com/KettuAI/Kettu/blob/6073550c93e2ba4f1b87ed13b4b4338a9f74642b/LICENSE-EXCEPTION)。

**验证方法**　在两个工作树分别准备同名文件。用另一个设备检查差异并拒绝一次变更，核对拒绝针对的具体工作树和任务。允许另一项测试变更后，只有目标副本应变化。
