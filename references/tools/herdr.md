# Herdr

[项目主页](https://github.com/herdrdev/herdr-app) · 更新日志 [0.1.21](https://github.com/herdrdev/herdr-app/blob/c42f0c057fad334580d554fe04acb6085ef35fcd/CHANGELOG.md) · [源码 c42f0c05](https://github.com/herdrdev/herdr-app/tree/c42f0c057fad334580d554fe04acb6085ef35fcd) · [版本索引](../versions.md)

**适用需求**　多台机器上的长时终端任务需要统一查看状态、定位待输入的窗格、断开客户端后再接回。只需 SSH 断线保持时先评估 [tmux](tmux.md)。

**接入与运行**　[启动表](https://github.com/herdrdev/herdr-app/blob/c42f0c057fad334580d554fe04acb6085ef35fcd/defaults/programs.json#L5-L16)覆盖 Claude Code、Codex（`codex --no-daemon`）、Antigravity CLI（`agy`）和 `dsh-tui`。[官方 DSH 包](https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/apps/cli/package.json#L1-L16)导出的 `dsh` 不能替代这个 TUI 的安装检查。[SSH 接入](https://herdr.dev/mobile/)要求执行主机与 core 在线。

**手机入口**　[Herdr 移动端](https://herdr.dev/mobile/) 通过 SSH 连接运行 `herdr-core` 的主机，可查看待输入的 Agent、打开对应终端和发送按键。单独的 Herdr TUI 不提供这条手机接入。应用内横幅不保证能收到锁屏推送。手机需独立具备到主机的 SSH 路径。

**状态与交接**　[herdr-core](https://github.com/herdrdev/herdr-core/blob/f53993c9c2eda4a904127a93e0d3520fbdb53943/crates/herdr-core/src/SKILL.md#L10-L58) 为终端分配地址。`hc run --bg` 启动助手，`hc send` 发送内容，可按发起方地址回信。等待状态依赖程序上报。完成通知与评审正文分开核对。[子进程默认随父进程结束](https://github.com/herdrdev/herdr-core/blob/f53993c9c2eda4a904127a93e0d3520fbdb53943/README.md#L134-L162)，[关闭窗口与关闭窗格](https://github.com/herdrdev/herdr-app/blob/c42f0c057fad334580d554fe04acb6085ef35fcd/README.md#L58-L74)分别对应保留和终止任务。

**限制与取舍**　定位的是终端地址，无法据此承诺恢复某款桌面客户端的历史或按消息获取回复。二开可用 [`hc schema` 和 `hc connect`](https://github.com/herdrdev/herdr-core/blob/f53993c9c2eda4a904127a93e0d3520fbdb53943/docs/commands.md#L53-L66)，核对[Apache-2.0 许可](https://github.com/herdrdev/herdr-core/blob/f53993c9c2eda4a904127a93e0d3520fbdb53943/LICENSE)及事件缺失时的处理。

**验证方法**　让两个测试终端分别持续输出和等待输入。重新连接后应定位到正确窗格。若需要回传，检查父终端只收到一次带来源和请求编号的答复。
