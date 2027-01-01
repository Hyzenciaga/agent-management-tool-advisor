# déjà vu

[项目主页](https://github.com/vshulcz/deja-vu) · 参考版本 [v0.27.1](https://github.com/vshulcz/deja-vu/releases/tag/v0.27.1) · [源码 5f81084c](https://github.com/vshulcz/deja-vu/tree/5f81084cd34ac35168562f6eb342682e29500f62) · [版本索引](../versions.md)

**适用需求**　跨客户端检索旧对话，定位当时做决定的原话、所属项目和来源，再按需生成交接材料。只有一个项目且已有决策记录时，先搜项目文件。

**接入与运行**　[索引与查询](https://github.com/vshulcz/deja-vu/blob/5f81084cd34ac35168562f6eb342682e29500f62/README.md#L51-L61)可使用独立二进制。语义检索、自动记忆和远程同步按实际需求评估。索引本身也可能包含敏感文本，限定数据来源和存放范围。

**状态与交接**　[兼容表](https://github.com/vshulcz/deja-vu/blob/5f81084cd34ac35168562f6eb342682e29500f62/README.md#L242-L264)区分 Resume 与 Handoff。Claude Code、Codex CLI 和 Antigravity 列有两项能力。DSH 列有 Handoff，未列原生 Resume，记录解析涉及 zstd。二开可对照 [DSH 适配器](https://github.com/vshulcz/deja-vu/blob/5f81084cd34ac35168562f6eb342682e29500f62/docs/registry/deepseek.md)与 [Antigravity 插件](https://github.com/vshulcz/deja-vu/blob/5f81084cd34ac35168562f6eb342682e29500f62/antigravity-plugin/README.md)。

**限制与取舍**　找到记录、向新对话附带摘要和继续控制原进程分别核实。若要让多个新任务都沿用有效规则，先维护项目约定，另比较 [Mnemon](mnemon.md)。

**验证方法**　在 A 与 B 两个测试项目留相反规则，再更新 A。检索 A 的历史决定时应定位原文、时间与项目。核对能否分辨当前规则和已作废版本，避免从 B 引入错误依据。
