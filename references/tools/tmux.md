# tmux

[项目主页](https://github.com/tmux/tmux) · 参考版本 [3.8b](https://github.com/tmux/tmux/releases/tag/3.8b) · [源码 2e7a5911](https://github.com/tmux/tmux/tree/2e7a5911a614c06df9d59690f4e7644101721406) · [版本索引](../versions.md)

**适用需求**　SSH 断线后接回远端仍在运行的终端进程。适合保留现有 CLI 与主机登录方式的用户。

**接入与运行**　按[手册](https://github.com/tmux/tmux/wiki/Getting-Started)在任务开始前，在执行主机建立会话。重连时需指向同一主机、用户和 tmux 服务。Codex、Claude Code、Antigravity CLI 等均按实际终端程序运行。

**状态与交接**　[会话命名和附着](https://github.com/tmux/tmux/blob/2e7a5911a614c06df9d59690f4e7644101721406/tmux.1)用于定位现有窗口与窗格。分离客户端后由服务保留终端。原程序继续管理模型登录、输入、上下文和工具审批。

**限制与取舍**　进程退出、服务结束或主机重启后，重新附着无法恢复已经停止的计算。仅靠终端复用也无法区分结构化审批和普通文本提示。需汇总等待状态时另查 [Herdr](herdr.md)。

**验证方法**　在命名测试会话运行带计数的无害进程，记录进程号。断开客户端再接回，核对进程号、计数增长和目录。单独列明无法覆盖的主机停机情形。
