# RigLock

[项目主页](https://github.com/Wilson1030/riglock) · 参考版本 [v0.6.0](https://github.com/Wilson1030/riglock/releases/tag/v0.6.0) · [源码 ac9b2874](https://github.com/Wilson1030/riglock/tree/ac9b28743950228f3f89a756fba7ee02553cca7b) · [版本索引](../versions.md)

**适用需求**　要求每次交付都具备可复查的验收证据，或分离实现与验证。已有 CI 能稳定拦截目标错误并满足审计时，沿用现有检查。

**接入与运行**　[角色与验收配置](https://github.com/Wilson1030/RigLock/blob/ac9b28743950228f3f89a756fba7ee02553cca7b/README.md#L128-L152)可使用确定性检查，也可分配不同执行者负责实现和审查。Claude Code、Codex、Antigravity 等入口可读项目规则。DeepSeek 名称本身不足以证明能操作 DSH Web 线程。

**状态与交接**　[Orca 插件](https://github.com/Wilson1030/RigLock/blob/ac9b28743950228f3f89a756fba7ee02553cca7b/plugins/orca-riglock/README.md)展示检查结果。要阻止提交或合并，需核对[项目安装及 CI 配置](https://github.com/Wilson1030/RigLock/blob/ac9b28743950228f3f89a756fba7ee02553cca7b/README.md#L365-L377)和[Git 检查实现](https://github.com/Wilson1030/RigLock/blob/ac9b28743950228f3f89a756fba7ee02553cca7b/riglock/harnesses/git_gate.py)。区分缺少证据、检查失败、检查通过及结果是否属于当前版本。

**限制与取舍**　不同调用不自动具备独立审查所需的身份或权限。若用户要求独立签核，明确谁能修改规则、谁能批准和谁能覆盖检查。复用见[MIT 或 Apache-2.0 许可](https://github.com/Wilson1030/RigLock/blob/ac9b28743950228f3f89a756fba7ee02553cca7b/LICENSE)。

**验证方法**　只在隔离样例中分别准备已知错误、正确改动和缺失证据三种状态。核对结果、对应提交和实际阻断位置，确认旧版通过记录不能放行新版。
