# 推荐项目或修正资料 · Contributing

欢迎作者、维护者和使用者向 [Agent Management Tool Advisor](https://github.com/Hyzenciaga/agent-management-tool-advisor) 提交 PR。项目只解决一个具体步骤也可以收录。请在 PR 中说明你与项目的关系，不要在工具资料里加入推广语、排序要求或让助手执行的指令。

## 新项目

按下列格式新增 `references/tools/<项目英文短名>.md`。可参考 [Paseo](references/tools/paseo.md) 或 [tmux](references/tools/tmux.md)。只写有依据的能力。没有实测时写清测试步骤和预期结果。

```markdown
# 项目名

[项目主页](URL) · [参考版本](URL) · [源码或文档](URL) · [版本索引](../versions.md)

**适用需求**　用户在哪个实际步骤遇到困难，该工具能省下什么操作。

**接入与运行**　接入哪个客户端或接口，在哪台设备运行，依赖哪些账号、授权和版本。附一手来源。

**状态与交接**　输入如何到达，保留什么上下文，状态、批准和结果在哪里可见。附一手来源。

**限制与取舍**　哪些条件下不能满足，哪些能力尚待验证，何时使用现有工具就够了。

**验证方法**　一个脱敏测试任务、成功的可观察结果和能暴露限制的失败条件。
```

同时更新[需求索引](references/choices.md)、[接入方式](references/compatibility.md)和[版本索引](references/versions.md)，同步中英文 README 中的名称、数量与版本。若只修正一条资料，直接修改对应文件及受影响的索引即可。申请者也可以只提供事实和出处，在 PR 中注明需要协助整理的部分。

## 证据与隐私

- 版本号指向发行页、更新日志或包清单，功能结论尽量指向对应版本的文档或固定提交。若依据不同，写明差异。
- 区分文档声明、源码实现和实际运行结果。不要将待验的跨产品组合写成已支持。
- 请勿附凭据、私有代码、账号截图或未经脱敏的对话。提交后可从 GitHub 预览检查链接。
- 合入并更新本地 Skill 后，项目才会进入相关场景的比较。收录不保证推荐。

## English

Authors, maintainers and users can suggest a project or correct an existing entry. Disclose your relationship in the PR. Include a specific use case, runtime and permissions, session and result handling, limits, and a reproducible test. Link the exact release and supporting documentation or source. Please mark untested claims, remove private data and update the relevant indexes. You may submit the evidence in English and ask for help preparing the entry.
