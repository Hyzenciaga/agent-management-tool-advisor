# Hermes Agent

[项目主页](https://github.com/NousResearch/hermes-agent) · 参考版本 [v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2) · [产品文档](https://hermesagent.com/docs/user-guide/features/skills) · [版本索引](../versions.md)

**适用需求**　多个消息入口需要复用个人偏好、检索历史或执行相同操作。确定性的项目规范优先写进有版本控制的项目说明。

**接入与运行**　[消息网关](https://hermesagent.com/docs/user-guide/messaging)提供多端入口。登录、数据范围和目标执行环境须按所用渠道核对。

**状态与交接**　[持久记忆](https://hermesagent.com/docs/user-guide/features/memory)保留长期事实和偏好，历史查询用于定位原话，[Skills](https://hermesagent.com/docs/user-guide/features/skills) 用于重复执行的步骤。三者按需要分别设置作用范围、更新与清除方式。

**限制与取舍**　同一模型或同一用户身份不能证明能接管 Codex、Claude Code、Antigravity 或 DSH 的原会话。只查原话先看 [déjà vu](deja-vu.md)，跨工具项目规则再看 [Mnemon](mnemon.md)。

**验证方法**　让两个测试项目使用不同的发布规则，只修改其中一个。换入口查询当前规则和出处，核对另一个项目没有变化。清除测试偏好后确认新会话不再沿用。
