# Mnemon

[项目主页](https://github.com/mnemon-dev/mnemon) · 参考版本 [v1.0.1](https://github.com/mnemon-dev/mnemon/releases/tag/v1.0.1) · [源码 a0dd75ae](https://github.com/mnemon-dev/mnemon/tree/a0dd75ae17781e9e05f3c7c147b9b868b5c2a773) · [版本索引](../versions.md)

**适用需求**　多个客户端需要复用同一项目的长期规则和决策依据。若有版本控制的项目说明能覆盖，优先保留该来源。

**接入与运行**　[记忆操作](https://github.com/mnemon-dev/mnemon/blob/a0dd75ae17781e9e05f3c7c147b9b868b5c2a773/README.md#L367-L419)由宿主模型决定记入、关联和检索的内容。[Claude Code 与 Codex](https://github.com/mnemon-dev/mnemon/blob/a0dd75ae17781e9e05f3c7c147b9b868b5c2a773/README.md#L136-L156)有接入及钩子。DSH 依赖 [dsh-mnemon 插件](https://github.com/mnemon-dev/mnemon/blob/a0dd75ae17781e9e05f3c7c147b9b868b5c2a773/README.md#L315-L341)。[自动检测逻辑](https://github.com/mnemon-dev/mnemon/blob/a0dd75ae17781e9e05f3c7c147b9b868b5c2a773/internal/memory/setup/detect.go)未确认提供等价的 Antigravity 自动接入。

**状态与交接**　项目级安装和数据分库存储需独立配置。通过[命名存储](https://github.com/mnemon-dev/mnemon/blob/a0dd75ae17781e9e05f3c7c147b9b868b5c2a773/README.md#L484-L496)核对每个进程使用的库。自定义接入可看 [Codex 钩子生成](https://github.com/mnemon-dev/mnemon/blob/a0dd75ae17781e9e05f3c7c147b9b868b5c2a773/internal/memory/setup/codex.go)，记录来源、作用域、适用版本和失效条件。

**限制与取舍**　模型检索存在遗漏或过期风险，强制条款仍以当前有效文件与检查为准。引入外部判断服务前确认发送范围。只需追溯历史时先看 [déjà vu](deja-vu.md)。

**验证方法**　更新测试项目 A 中的一条规则，B 保留原值。分别在新会话核对值与原文来源，撤销过期条目后再查。出现串库或持续引用旧值时，停用自动写入并回到项目说明。
