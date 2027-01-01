<h1 align="center">Agent Management Tool Advisor</h1>

<p align="center">
  <a href="README.md"><img src=".github/badges/zh.svg" alt="简体中文" height="26"></a>
  <a href="README.en.md"><img src=".github/badges/en.svg" alt="English" height="26"></a>
  <a href="https://hits.sh/github.com/Hyzenciaga/agent-management-tool-advisor/" title="Hits.sh"><img src="https://hits.sh/github.com/Hyzenciaga/agent-management-tool-advisor.svg?label=README%20views&amp;color=0f766e" alt="README views" height="26"></a>
</p>

**Choose how to manage your coding agents across subscriptions, projects and computers.**

Advisor uses your current task, project and primary development environment to check whether the tools you already have cover the job. If a step is missing, it compares relevant alternatives or outlines a small integration.

- **[5 development environments](references/runtime.md)** — Compare Codex, Claude Code, Claude Desktop, Antigravity and DeepSeek Harness across CLI, chat, desktop and SDK. Check queues, context, approvals and how results return.
- **[25 tools](references/choices.md)** — Look up [Orca](references/tools/orca.md), [T3 Code](references/tools/t3-code.md), [Multica](references/tools/multica.md) and others by task. Check prerequisites, limits and a focused test for each option.
- **[How Advisor decides](references/selection.md)** — Check hard constraints first, then compare manual effort, cost and maintenance. A single assistant or a built-in feature may be enough.

For a code review, calling a model, seeing uncommitted changes and sending feedback to the original conversation are three separate capabilities. If no tool covers the handoff, Advisor can outline which interfaces to reuse, what to build and how to test it.

## Quick Start

Send this to the AI assistant you use.

```text
Install the skill from https://github.com/Hyzenciaga/agent-management-tool-advisor for this client, prefer project scope, preserve local edits and verify that you can invoke it. If you need my help, give me only the next manual step.
```

<details>
<summary>Install from the command line instead</summary>

Run this from the project root with Node.js and npm installed.

```sh
npx skills add Hyzenciaga/agent-management-tool-advisor
```

If the [Skills CLI](https://github.com/vercel-labs/skills) prompts you, select your client and project scope. Append `-a claude-code` to target Claude Code. See [installation notes](INSTALL.md) for other clients.

</details>

## Try it

| Client | Invoke |
| --- | --- |
| Codex CLI / IDE | `$agent-management-tool-advisor` |
| Claude Code | `/agent-management-tool-advisor` |
| Antigravity / DSH Web | `/agent-management-tool-advisor` |
| Claude Desktop chat / Cowork | Ask for Agent Management Tool Advisor by name |

Start in your project. Advisor uses the current task, authorized project files and relevant memory available to the host. It does not search private chats, scan unrelated projects or install recommended tools. If the client cannot access files, give it one short, sanitized example.

> Codex and Claude Code run on a Mac mini at home. When I’m out, I want to review code and start tasks from my laptop. After I close the lid, I still want to check progress, reply and approve actions on my phone. What’s the simplest setup?

Expect a recommendation, a reason and one check. If the current setup is enough, Advisor stops there. For a build plan, ask it to turn the missing step into an implementation task for your agent.

| What gets in your way? | What Advisor checks |
| --- | --- |
| [Multiple agents](references/selection.md#2-单独判断需要几个执行者) | Would independent work save more time than handoffs and review cost? |
| [Multiple subscriptions](references/choices.md#多订阅与计费) | Which tools can use the plans you already pay for? |
| [Multiple projects](references/choices.md#多项目与工作台) | Can you spot the session waiting for a reply without opening every window? |
| [Remote access from a laptop and phone](references/remote-access.md) | How can I keep tasks running at home, work remotely from my laptop and use my phone to track progress and approve actions? |

## Development environments and tools

Checked 2027-01-01 · [Versions and sources](references/versions.md) · [Client behavior](references/runtime.md) · [Tool comparison](references/choices.md)

| Development environment | Reference version |
| --- | --- |
| Codex | CLI [v0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0) |
| Antigravity | App [v2.43.1](https://antigravity.google/docs/changelog/) · CLI [v1.6.7](https://antigravity.google/docs/changelog/?tab=cli) |
| Claude Code | [v2.1.358](https://github.com/anthropics/claude-code/releases/tag/v2.1.358) |
| Claude Desktop | [v20.12914.0](https://claude.com/docs/cowork/changelog) |
| DeepSeek Harness | [v0.4.1-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.1-alpha.1) (alpha) |

<details open>
<summary><strong>25 tools and reference versions</strong></summary>

| Use case | Tools and versions |
| --- | --- |
| Workspaces | Orca [v1.4.329](https://github.com/stablyai/orca/releases/tag/v1.4.329) · T3 Code [v0.1.18](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18) · Workmoor [0.1.21](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/apps/desktop/package.json) · Paseo [v0.23.3](https://github.com/getpaseo/paseo/releases/tag/v0.23.3) · Kettu [v0.2.4](https://github.com/KettuAI/Kettu/releases/tag/v0.2.4) |
| Editors and terminals | Herdr [0.1.21](https://github.com/herdrdev/herdr-app/blob/c42f0c057fad334580d554fe04acb6085ef35fcd/CHANGELOG.md) · Okena [v0.50.1](https://github.com/contember/okena/releases/tag/v0.50.1) · Alma [0.4.3250](https://github.com/yetone/alma/blob/1cbd573bf4e6d80d50cabf693fad7a95ac470a6a/package.json) · Zed [v1.33.0](https://github.com/zed-industries/zed/releases/tag/v1.33.0) · tmux [3.8b](https://github.com/tmux/tmux/releases/tag/3.8b) · kitty [v0.51.1](https://github.com/kovidgoyal/kitty/releases/tag/v0.51.1) |
| Collaboration and dispatch | Multica [v0.19.2](https://github.com/multica-ai/multica/releases/tag/v0.19.2) · Codex Host [v0.71.0](https://github.com/BytePioneer-AI/codex-host/releases/tag/v0.71.0) · Orchbee [v0.1.0-beta.38](https://github.com/i-need-token/orchbee/releases/tag/v0.1.0-beta.38) · Codync [v2.67.0](https://github.com/leepokai/Codync/releases/tag/v2.67.0) · Larkline [v0.10.0](https://github.com/luozhouyang/larkline/releases/tag/v0.10.0) · acpx [v0.28.0](https://github.com/openclaw/acpx/releases/tag/v0.28.0) |
| Assistants and interfaces | OpenCode [v2.7.0](https://github.com/anomalyco/opencode/releases/tag/v2.7.0) · OpenClaw [v2026.12.26](https://github.com/openclaw/openclaw/releases/tag/v2026.12.26) · Hermes Agent [v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2) · 知了 Desktop AI [v0.20.2](https://github.com/eccstartup/desktop-ai/releases/tag/v0.20.2) |
| Checks, routing and memory | RigLock [v0.6.0](https://github.com/Wilson1030/riglock/releases/tag/v0.6.0) · Magpie [v0.1.8189](https://github.com/yetone/magpie/releases/tag/v0.1.8189) · déjà vu [v0.27.1](https://github.com/vshulcz/deja-vu/releases/tag/v0.27.1) · Mnemon [v1.0.1](https://github.com/mnemon-dev/mnemon/releases/tag/v1.0.1) |

</details>

Herdr uses its changelog. Alma and Workmoor use package manifests. See the source notes for the scope of each check.

[Skill instructions](SKILL.md) · [Compatibility](references/compatibility.md) · [Integration design](references/recipes.md) · [Installation and usage](INSTALL.md) · The detailed reference notes are in Chinese. You can request a recommendation in English.

## Recommend a project

Built something that saves a step? Tried a tool that filled a gap? Both authors and users are welcome to submit a pull request.

1. Use the [contribution template](CONTRIBUTING.md) to add a tool or correct its existing entry.
2. Include your relationship to the project, who benefits, when to skip it, a primary source and a reproducible test.
3. [Open a pull request](https://github.com/Hyzenciaga/agent-management-tool-advisor/compare). Leave out credentials, private code and personal chat logs.

Once merged, the project is available for consideration to users who update their copy. Recommendations depend on the task and evidence. GitHub stars and authorship carry no extra weight.

[MIT License](LICENSE)

<sub>Hits.sh counts badge requests across both languages from the day the counter was added. Caching and repeat visits can affect the total.</sub>
