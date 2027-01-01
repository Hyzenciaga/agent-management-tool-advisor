# kitty

[项目主页](https://github.com/kovidgoyal/kitty) · 参考版本 [v0.51.1](https://github.com/kovidgoyal/kitty/releases/tag/v0.51.1) · [源码 63559cbd](https://github.com/kovidgoyal/kitty/tree/63559cbd3329e43bc9fffac8736f70ded567b9f8) · [版本索引](../versions.md)

**适用需求**　多个本地 CLI 频繁切错目录或输入到错误窗口，需要稳定的标签、布局和项目位置。

**接入与运行**　用[窗口布局](https://sw.kovidgoyal.net/kitty/overview/)把每个项目和测试输出放入可辨认的标签和窗格。现有终端已能满足时先调整标题与位置。

**状态与交接**　[窗口行为](https://github.com/kovidgoyal/kitty/blob/63559cbd3329e43bc9fffac8736f70ded567b9f8/docs/overview.rst)解决输入焦点和空间排列。实际会话、模型登录、上下文、命令及权限提示由窗口内的程序管理。

**限制与取舍**　布局恢复不保证原进程保留。需要断线重连查 [tmux](tmux.md)，需跨终端识别阻塞查 [Herdr](herdr.md)。仅为排列窗口无需改变执行者数量。

**验证方法**　在同名分支的两个目录中显示不同标记。切换焦点后只向指定目录输入，检查误投次数。若问题来自无法识别等待状态，继续调整布局的价值有限。
