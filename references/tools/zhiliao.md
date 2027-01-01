# 知了 Desktop AI

[项目主页](https://github.com/eccstartup/desktop-ai) · 参考版本 [v0.20.2](https://github.com/eccstartup/desktop-ai/releases/tag/v0.20.2) · [源码 bde22860](https://github.com/eccstartup/desktop-ai/tree/bde228606b5fcaa5274239915b3cb464223aaf7a) · [版本索引](../versions.md)

**适用需求**　把浏览器、文档或终端中选中的文字送给桌面助手，减少跨窗口复制。需要语音或框选时另行评估相应授权。

**接入与运行**　[目标平台](https://github.com/eccstartup/desktop-ai/blob/bde228606b5fcaa5274239915b3cb464223aaf7a/README.md)为 Apple Silicon Mac 和 macOS 26，需自备模型连接。项目标注当前包未做 Apple 公证。文字聊天、选区、屏幕和麦克风各有不同的权限要求。

**状态与交接**　[角色协作](https://github.com/eccstartup/desktop-ai/blob/bde228606b5fcaa5274239915b3cb464223aaf7a/docs/collaboration-missions.zh-CN.md)可分工作区和工具。实际使用鼠标、键盘的任务需轮流获取全局 UI 控制。应用退出后任务能否继续需单独验证。

**限制与取舍**　已有 Chat 的续接、审批和原线程写回均缺直接证据。只需偶尔复制文字或无法开放对应权限时保留手动操作。二开先查[系统授权状态](https://github.com/eccstartup/desktop-ai/blob/bde228606b5fcaa5274239915b3cb464223aaf7a/src/main/permissions.ts)和[扩展边界](https://github.com/eccstartup/desktop-ai/blob/bde228606b5fcaa5274239915b3cb464223aaf7a/docs/adr/0001-interoperable-context-boundaries.md)。

**验证方法**　在两段虚构日志中仅选中一段，不授予整屏读取。核对助手实际收到的范围、目标工作区以及操作能否被中止。
