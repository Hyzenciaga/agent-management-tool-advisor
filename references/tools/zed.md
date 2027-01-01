# Zed

[项目主页](https://github.com/zed-industries/zed) · 参考版本 [v1.33.0](https://github.com/zed-industries/zed/releases/tag/v1.33.0) · [源码 a83ce671](https://github.com/zed-industries/zed/tree/a83ce67129ca2ba66addf5f5707cd2aa775f9f5b) · [版本索引](../versions.md)

**适用需求**　希望在编辑器内把当前代码、文件定位、外部编程助手和命令行放在一起，减少在编辑器与外部窗口间切换。

**接入与运行**　[外部 Agent](https://zed.dev/docs/ai/external-agents)可通过 ACP 接入面板。Claude Agent 与 Codex 按各自登录和计费方式运行。[Agent 注册表与终端线程](https://github.com/zed-industries/zed/blob/a83ce67129ca2ba66addf5f5707cd2aa775f9f5b/docs/src/ai/external-agents.md)分别核实。只需直接启动现有 CLI 时先评估终端线程。

**状态与交接**　ACP 指明编辑器调用外部执行器的方向。核实当前项目、所选文件和编辑器未保存缓冲区是否进入实际请求。终端程序看到的磁盘内容可能不同。

**限制与取舍**　未核实 Antigravity 和 DSH 在目标版本的具体启动命令与历史恢复。两侧都支持 ACP 无法证明能接管已有桌面任务。若现有 IDE 扩展已满足，维持原编辑器。

**验证方法**　分别准备已保存、尚未保存的两处改动。让目标入口指出两处当前内容和路径，切换项目后再测。只读取磁盘版本时，明确需要先保存或显式附上差异。
