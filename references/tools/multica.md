# Multica

[项目主页](https://github.com/multica-ai/multica) · 参考版本 [v0.19.2](https://github.com/multica-ai/multica/releases/tag/v0.19.2) · [源码 394e6357](https://github.com/multica-ai/multica/tree/394e6357c370366103cc6766943c1355532644f7) · [版本索引](../versions.md)

**适用需求**　团队按工单分派任务、记录负责人、在同一任务内复核并保留结果。仅需整理个人窗口时，先用现有项目视图。

**接入与运行**　[网页端](https://github.com/multica-ai/multica/blob/394e6357c370366103cc6766943c1355532644f7/README.md#L151-L155)管理任务，运行器在已配置的执行机运行，[离线时任务可能排队](https://github.com/multica-ai/multica/blob/394e6357c370366103cc6766943c1355532644f7/apps/docs/content/docs/mentioning-agents.zh.mdx#L34-L37)。[权限模型](https://multica.ai/docs/zh/security-model)涉及守护进程账号权限和自动处理工具批准。要求人工逐次放行时，先验证执行端能强制限制写入。

**状态与交接**　[个人 Chat](https://github.com/multica-ai/multica/blob/394e6357c370366103cc6766943c1355532644f7/apps/docs/content/docs/chat.zh.mdx#L10-L14) 与[任务评论](https://github.com/multica-ai/multica/blob/394e6357c370366103cc6766943c1355532644f7/apps/docs/content/docs/mentioning-agents.zh.mdx#L101-L111)分离。在任务评论里 @另一执行者，约定谁终审和何时停止。[运行器](https://multica.ai/docs/zh/providers)会尝试恢复可访问的原会话，失败可新开。Codex、Claude Code 和 Antigravity 的运行中插话取决于版本与环境。Antigravity 还需满足非 Windows、目录或工作树条件。DSH 按后续轮次处理。

**限制与取舍**　[自托管](https://github.com/multica-ai/multica/blob/394e6357c370366103cc6766943c1355532644f7/apps/docs/content/docs/install-agent-runtime.zh.mdx#L130-L139)需要专用 profile。[桥接包 b0e50751](https://github.com/multica-ai/dsh-multica-runtime/blob/b0e5075170b0e4328e962bd3536b24c291651ca5/package.json#L32-L35)声明 `>=0.2.2-rc.1 <0.3.0`，排除本次收录的 DSH `0.4.1-alpha.1`。其他桥版本单独核对。支持范围内用 [`dsh --profile multica --probe`](https://github.com/multica-ai/dsh-multica-runtime/blob/b0e5075170b0e4328e962bd3536b24c291651ca5/README.md#L40-L49) 检查协议版本 1，适配见 [dsh.go](https://github.com/multica-ai/multica/blob/394e6357c370366103cc6766943c1355532644f7/server/pkg/agent/dsh.go#L32-L67)。对外托管或改品牌前核对[Multica License 附加条件与适用范围](https://github.com/multica-ai/multica/blob/394e6357c370366103cc6766943c1355532644f7/LICENSE#L24-L56)。

**验证方法**　在低权限测试项目用一张工单进行一次交付和一次复核。核对责任人、任务 ID、材料版本、执行记录和明确的停止条件。模拟离线重连，确认没有重复执行或把新会话当成原线程。
