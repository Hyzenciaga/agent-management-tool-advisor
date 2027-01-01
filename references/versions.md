# 版本索引 · Version index

2027-01-01 09:16 UTC · 5 ADE · 25 tools

版本号链接到当次查到的发布页、更新日志或源码清单。选型时先匹配用户实际使用的客户端、版本和执行环境。项目资料按所列源码或官方文档整理。版本不一致时，只复核会改变结论的功能。未在用户环境逐款联调。

Version links point to releases, changelogs or package manifests at the snapshot date. The evidence column identifies the sources used by the guide. Check version-sensitive claims against the installed client.

## 开发环境 · Development environments

| ADE | 版本 · Version | 入口 · Interfaces |
| --- | --- | --- |
| Codex | CLI [v0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0) | [CLI / Desktop / IDE / SDK](ade/codex.md) |
| Antigravity | App [v2.43.1](https://antigravity.google/docs/changelog/) · CLI [v1.6.7](https://antigravity.google/docs/changelog/?tab=cli) | [App / CLI / ACP](ade/antigravity.md) |
| Claude Code | [v2.1.358](https://github.com/anthropics/claude-code/releases/tag/v2.1.358) | [CLI / SDK](ade/claude-code.md) |
| Claude Desktop | [v20.12914.0](https://claude.com/docs/cowork/changelog) | [Chat / Cowork / Code](ade/claude-desktop.md) |
| DeepSeek Harness | [v0.4.1-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.1-alpha.1) (alpha) | [Web / Desktop / CLI / ACP](ade/deepseek-harness.md) |

Codex 的版本号仅对应 CLI。Claude Desktop 本次更新日志列出随附的 Claude Code 2.1.358，两者仍按不同产品标注。Antigravity 的 App 和 CLI 分别编号。DSH 采用预发布版。

Codex is versioned here by its CLI. Claude Desktop and its bundled Claude Code have separate version numbers, as do Antigravity App and CLI. DSH is a prerelease.

## 项目与工作台 · Workspaces

| 项目 · Project | 版本 · Version | 依据 · Evidence | 能力 · Guide |
| --- | --- | --- | --- |
| [Orca](https://github.com/stablyai/orca) | [v1.4.329](https://github.com/stablyai/orca/releases/tag/v1.4.329) | [5a6360b9](https://github.com/stablyai/orca/tree/5a6360b9346d8fe229f2f22177e8ae18d0f67cc9) | [接入与限制 · Notes](tools/orca.md) |
| [T3 Code](https://github.com/pingdotgg/t3code) | [v0.1.18](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18) | [9ed15ebc](https://github.com/pingdotgg/t3code/tree/9ed15ebc47d9f639541004bb7aa436b7636d6439) | [接入与限制 · Notes](tools/t3-code.md) |
| [Workmoor](https://github.com/Dannieeth/workmoor) | [0.1.21](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/apps/desktop/package.json) · Desktop manifest | [40fe2904](https://github.com/Dannieeth/workmoor/tree/40fe29044f83a42d36d5a8a31bd990694b267738) | [接入与限制 · Notes](tools/workmoor.md) |
| [Paseo](https://github.com/getpaseo/paseo) | [v0.23.3](https://github.com/getpaseo/paseo/releases/tag/v0.23.3) | [3488aee0](https://github.com/getpaseo/paseo/tree/3488aee0ed142fb5d231dabfb001b97d7188fdd3) | [接入与限制 · Notes](tools/paseo.md) |
| [Kettu](https://github.com/KettuAI/Kettu) | [v0.2.4](https://github.com/KettuAI/Kettu/releases/tag/v0.2.4) | [6073550c](https://github.com/KettuAI/Kettu/tree/6073550c93e2ba4f1b87ed13b4b4338a9f74642b) | [接入与限制 · Notes](tools/kettu.md) |

## 编辑器与终端 · Editors and terminals

| 项目 · Project | 版本 · Version | 依据 · Evidence | 能力 · Guide |
| --- | --- | --- | --- |
| [Herdr](https://github.com/herdrdev/herdr-app) | [0.1.21](https://github.com/herdrdev/herdr-app/blob/c42f0c057fad334580d554fe04acb6085ef35fcd/CHANGELOG.md) · Changelog | [c42f0c05](https://github.com/herdrdev/herdr-app/tree/c42f0c057fad334580d554fe04acb6085ef35fcd) | [接入与限制 · Notes](tools/herdr.md) |
| [Okena](https://github.com/contember/okena) | [v0.50.1](https://github.com/contember/okena/releases/tag/v0.50.1) | [b01c7815](https://github.com/contember/okena/tree/b01c7815967de93192776338fca4516aaa6e94db) | [接入与限制 · Notes](tools/okena.md) |
| [Alma](https://github.com/yetone/alma) | [0.4.3250](https://github.com/yetone/alma/blob/1cbd573bf4e6d80d50cabf693fad7a95ac470a6a/package.json) · Package manifest | [1cbd573b](https://github.com/yetone/alma/tree/1cbd573bf4e6d80d50cabf693fad7a95ac470a6a) | [接入与限制 · Notes](tools/alma.md) |
| [Zed](https://github.com/zed-industries/zed) | [v1.33.0](https://github.com/zed-industries/zed/releases/tag/v1.33.0) | [a83ce671](https://github.com/zed-industries/zed/tree/a83ce67129ca2ba66addf5f5707cd2aa775f9f5b) | [接入与限制 · Notes](tools/zed.md) |
| [tmux](https://github.com/tmux/tmux) | [3.8b](https://github.com/tmux/tmux/releases/tag/3.8b) | [2e7a5911](https://github.com/tmux/tmux/tree/2e7a5911a614c06df9d59690f4e7644101721406) | [接入与限制 · Notes](tools/tmux.md) |
| [kitty](https://github.com/kovidgoyal/kitty) | [v0.51.1](https://github.com/kovidgoyal/kitty/releases/tag/v0.51.1) | [63559cbd](https://github.com/kovidgoyal/kitty/tree/63559cbd3329e43bc9fffac8736f70ded567b9f8) | [接入与限制 · Notes](tools/kitty.md) |

## 协作与任务分发 · Collaboration and dispatch

| 项目 · Project | 版本 · Version | 依据 · Evidence | 能力 · Guide |
| --- | --- | --- | --- |
| [Multica](https://github.com/multica-ai/multica) | [v0.19.2](https://github.com/multica-ai/multica/releases/tag/v0.19.2) | [394e6357](https://github.com/multica-ai/multica/tree/394e6357c370366103cc6766943c1355532644f7) | [接入与限制 · Notes](tools/multica.md) |
| [Codex Host](https://github.com/BytePioneer-AI/codex-host) | [v0.71.0](https://github.com/BytePioneer-AI/codex-host/releases/tag/v0.71.0) | [7075e3f1](https://github.com/BytePioneer-AI/codex-host/tree/7075e3f1b22f77eac63694a1837e006bed43d452) | [接入与限制 · Notes](tools/codex-host.md) |
| [Orchbee](https://github.com/i-need-token/orchbee) | [v0.1.0-beta.38](https://github.com/i-need-token/orchbee/releases/tag/v0.1.0-beta.38) · Beta | [408fc749](https://github.com/i-need-token/orchbee/tree/408fc74950269f2ef0415a4bb7097776cc520dfd) | [接入与限制 · Notes](tools/orchbee.md) |
| [Codync](https://github.com/leepokai/Codync) | [v2.67.0](https://github.com/leepokai/Codync/releases/tag/v2.67.0) | [a252175b](https://github.com/leepokai/Codync/tree/a252175b07bbd5a001b638ceffe3c8d6e4709ef4) | [接入与限制 · Notes](tools/codync.md) |
| [Larkline](https://github.com/luozhouyang/larkline) | [v0.10.0](https://github.com/luozhouyang/larkline/releases/tag/v0.10.0) | [252c4a71](https://github.com/luozhouyang/larkline/tree/252c4a71244a758d7a4310c5f828ce463142cc92) | [接入与限制 · Notes](tools/larkline.md) |
| [acpx](https://github.com/openclaw/acpx) | [v0.28.0](https://github.com/openclaw/acpx/releases/tag/v0.28.0) | [886320c3](https://github.com/openclaw/acpx/tree/886320c3c43021acb6e31509bdf0f841d56f03f5) | [接入与限制 · Notes](tools/acpx.md) |

## 助手与入口 · Assistants and interfaces

| 项目 · Project | 版本 · Version | 依据 · Evidence | 能力 · Guide |
| --- | --- | --- | --- |
| [OpenCode](https://github.com/anomalyco/opencode) | [v2.7.0](https://github.com/anomalyco/opencode/releases/tag/v2.7.0) | [Docs](https://opencode.ai/docs/agents/) | [接入与限制 · Notes](tools/opencode.md) |
| [OpenClaw](https://github.com/openclaw/openclaw) | [v2026.12.26](https://github.com/openclaw/openclaw/releases/tag/v2026.12.26) | [e2d28ec6](https://github.com/openclaw/openclaw/tree/e2d28ec6151213ac85e13394425adc7414bca713) | [接入与限制 · Notes](tools/openclaw.md) |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | [v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2) | [Docs](https://hermesagent.com/docs/user-guide/features/skills) | [接入与限制 · Notes](tools/hermes-agent.md) |
| [知了 Desktop AI](https://github.com/eccstartup/desktop-ai) | [v0.20.2](https://github.com/eccstartup/desktop-ai/releases/tag/v0.20.2) | [bde22860](https://github.com/eccstartup/desktop-ai/tree/bde228606b5fcaa5274239915b3cb464223aaf7a) | [接入与限制 · Notes](tools/zhiliao.md) |

## 验收、路由与记忆 · Checks, routing and memory

| 项目 · Project | 版本 · Version | 依据 · Evidence | 能力 · Guide |
| --- | --- | --- | --- |
| [RigLock](https://github.com/Wilson1030/riglock) | [v0.6.0](https://github.com/Wilson1030/riglock/releases/tag/v0.6.0) | [ac9b2874](https://github.com/Wilson1030/riglock/tree/ac9b28743950228f3f89a756fba7ee02553cca7b) | [接入与限制 · Notes](tools/riglock.md) |
| [Magpie](https://github.com/yetone/magpie) | [v0.1.8189](https://github.com/yetone/magpie/releases/tag/v0.1.8189) | [f7f7387e](https://github.com/yetone/magpie/tree/f7f7387efef31755507354011a6c0d541d3f25a4) | [接入与限制 · Notes](tools/magpie.md) |
| [déjà vu](https://github.com/vshulcz/deja-vu) | [v0.27.1](https://github.com/vshulcz/deja-vu/releases/tag/v0.27.1) | [5f81084c](https://github.com/vshulcz/deja-vu/tree/5f81084cd34ac35168562f6eb342682e29500f62) | [接入与限制 · Notes](tools/deja-vu.md) |
| [Mnemon](https://github.com/mnemon-dev/mnemon) | [v1.0.1](https://github.com/mnemon-dev/mnemon/releases/tag/v1.0.1) | [a0dd75ae](https://github.com/mnemon-dev/mnemon/tree/a0dd75ae17781e9e05f3c7c147b9b868b5c2a773) | [接入与限制 · Notes](tools/mnemon.md) |

## 版本差异 · Version notes

- [Multica 的 DSH 桥](tools/multica.md)在[桥提交 b0e50751](https://github.com/multica-ai/dsh-multica-runtime/blob/b0e5075170b0e4328e962bd3536b24c291651ca5/package.json#L32-L35) 中要求 `>=0.2.2-rc.1 <0.3.0`。表中的 DSH 预发布版超出该范围。The bundled DSH snapshot falls outside this bridge’s declared range.

- Paseo 发布页为 v0.23.3。包内关于任务回传的[编排说明](https://github.com/getpaseo/paseo/blob/v0.23.2/public-docs/orchestration.md)核到 v0.23.2。The handoff guide was checked against v0.23.2.
- Herdr 采用桌面仓库的更新日志。Alma 和 Workmoor 采用指定提交中的包版本。三者均未从 GitHub Releases 获取正式发布号。These are changelog or manifest versions.
- Orchbee 的标签为 beta。工具可能采用不同许可和更新周期。核对价格、订阅授权或可否二开时请查看具体版本的条款。Check the applicable terms before choosing a subscription or a fork.
