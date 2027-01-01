<h1 align="center">Agent Management Tool Advisor</h1>

<p align="center">
  <a href="README.md"><img src=".github/badges/zh.svg" alt="简体中文" height="26"></a>
  <a href="README.en.md"><img src=".github/badges/en.svg" alt="English" height="26"></a>
  <a href="https://hits.sh/github.com/Hyzenciaga/agent-management-tool-advisor/" title="Hits.sh"><img src="https://hits.sh/github.com/Hyzenciaga/agent-management-tool-advisor.svg?label=README%20views&amp;color=0f766e" alt="README views" height="26"></a>
</p>

<p align="center">
  <a href="https://github.com/topics/agent-skills"><img src="https://img.shields.io/badge/Agent%20Skill-0f766e?style=flat" alt="Agent Skill"></a>
  <a href="https://github.com/topics/ade"><img src="https://img.shields.io/badge/ADE-0f766e?style=flat" alt="ADE"></a>
  <a href="https://github.com/topics/orca"><img src="https://img.shields.io/badge/Orca-334155?style=flat" alt="Orca"></a>
  <a href="https://github.com/topics/t3-code"><img src="https://img.shields.io/badge/T3%20Code-334155?style=flat" alt="T3 Code"></a>
  <a href="https://github.com/topics/multica"><img src="https://img.shields.io/badge/Multica-334155?style=flat" alt="Multica"></a>
</p>

**Let your agent use your project and primary development environment to recommend a setup, compare tools or plan a custom integration.**

Advisor includes two research guides so your agent can start with the relevant facts and check only the gaps that matter to your setup.

- **[Development environments and APIs](references/runtime.md)** — Codex, Antigravity, Claude Code, Claude Desktop and DeepSeek Harness. Compare CLI, chat, desktop and SDK behavior, including when queued messages arrive, which context survives, who approves actions and how results get back.
- **[Management tools and open-source projects](references/choices.md)** — [Orca](https://github.com/stablyai/orca) and 24 alternatives or companion projects, including [T3 Code](https://github.com/pingdotgg/t3code) and [Multica](https://github.com/multica-ai/multica). Check what each can connect to, where it helps and what it cannot preserve.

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

If the [Skills CLI](https://github.com/vercel-labs/skills) prompts you, select your client and project scope. Append `-a claude-code` to target Claude Code. See [installation notes](references/native.md) for other clients.

</details>

## Try it

| Client | Invoke |
| --- | --- |
| Codex CLI / IDE | `$agent-management-tool-advisor` |
| Claude Code | `/agent-management-tool-advisor` |
| Antigravity / DSH Web | `/agent-management-tool-advisor` |
| Claude Desktop chat / Cowork | Ask for Agent Management Tool Advisor by name |

Start in your project. Advisor uses the current task, authorized project files and relevant memory available to the host. It does not search private chats, scan unrelated projects or install recommended tools. If the client cannot access files, give it one short, sanitized example.

> I use Claude Code. I need to approve a running task from my phone over lunch. My laptop stays awake.

Expect a recommendation, a reason and one check. If the current setup is enough, Advisor stops there. For a build plan, ask it to turn the missing step into an implementation task for your agent.

| What gets in your way? | What Advisor checks |
| --- | --- |
| Multiple agents | Would independent work save more time than handoffs and review cost? |
| Multiple subscriptions | Which tools can use the plans you already pay for? |
| Multiple projects | Can you spot the session waiting for a reply without opening every window? |
| Multiple machines | Can you return to the running task from another device? |

## Development environments and tools

Checked 2027-01-01 · [Versions and sources](references/versions.md) · [Client behavior](references/runtime.md) · [Tool comparison](references/choices.md)

| Development environment | Reference version |
| --- | --- |
| Codex | CLI [v0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0) |
| Antigravity | App [v2.43.1](https://antigravity.google/docs/changelog/) · CLI [v1.6.7](https://antigravity.google/docs/changelog/?tab=cli) |
| Claude Code | [v2.1.358](https://github.com/anthropics/claude-code/releases/tag/v2.1.358) |
| Claude Desktop | [v20.12914.0](https://claude.com/docs/cowork/changelog) |
| DeepSeek Harness | [v0.4.1-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.1-alpha.1) (alpha) |

<details>
<summary>View all 25 tools and reference versions</summary>

| Use case | Tools and versions |
| --- | --- |
| Workspaces | Orca [v1.4.329](https://github.com/stablyai/orca/releases/tag/v1.4.329) · T3 Code [v0.1.18](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18) · Workmoor [0.1.21](https://github.com/Dannieeth/workmoor/blob/40fe29044f83a42d36d5a8a31bd990694b267738/apps/desktop/package.json) · Paseo [v0.23.3](https://github.com/getpaseo/paseo/releases/tag/v0.23.3) · Kettu [v0.2.4](https://github.com/KettuAI/Kettu/releases/tag/v0.2.4) |
| Editors and terminals | Herdr [0.1.21](https://github.com/herdrdev/herdr-app/blob/c42f0c057fad334580d554fe04acb6085ef35fcd/CHANGELOG.md) · Okena [v0.50.1](https://github.com/contember/okena/releases/tag/v0.50.1) · Alma [0.4.3250](https://github.com/yetone/alma/blob/1cbd573bf4e6d80d50cabf693fad7a95ac470a6a/package.json) · Zed [v1.33.0](https://github.com/zed-industries/zed/releases/tag/v1.33.0) · tmux [3.8b](https://github.com/tmux/tmux/releases/tag/3.8b) · kitty [v0.51.1](https://github.com/kovidgoyal/kitty/releases/tag/v0.51.1) |
| Collaboration and dispatch | Multica [v0.19.2](https://github.com/multica-ai/multica/releases/tag/v0.19.2) · Codex Host [v0.71.0](https://github.com/BytePioneer-AI/codex-host/releases/tag/v0.71.0) · Orchbee [v0.1.0-beta.38](https://github.com/i-need-token/orchbee/releases/tag/v0.1.0-beta.38) · Codync [v2.67.0](https://github.com/leepokai/Codync/releases/tag/v2.67.0) · Larkline [v0.10.0](https://github.com/luozhouyang/larkline/releases/tag/v0.10.0) · acpx [v0.28.0](https://github.com/openclaw/acpx/releases/tag/v0.28.0) |
| Assistants and interfaces | OpenCode [v2.7.0](https://github.com/anomalyco/opencode/releases/tag/v2.7.0) · OpenClaw [v2026.12.26](https://github.com/openclaw/openclaw/releases/tag/v2026.12.26) · Hermes Agent [v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2) · 知了 Desktop AI [v0.20.2](https://github.com/eccstartup/desktop-ai/releases/tag/v0.20.2) |
| Checks, routing and memory | RigLock [v0.6.0](https://github.com/Wilson1030/riglock/releases/tag/v0.6.0) · Magpie [v0.1.8189](https://github.com/yetone/magpie/releases/tag/v0.1.8189) · déjà vu [v0.27.1](https://github.com/vshulcz/deja-vu/releases/tag/v0.27.1) · Mnemon [v1.0.1](https://github.com/mnemon-dev/mnemon/releases/tag/v1.0.1) |

</details>

Herdr uses its changelog. Alma and Workmoor use package manifests. See the source notes for the scope of each check.

[Decision rules](SKILL.md) · [Installation and usage](references/native.md) · The detailed reference notes are in Chinese. You can request a recommendation in English.

## Recommend a project

Built something that saves a step? Tried a tool that filled a gap? Both authors and users are welcome to submit a pull request.

1. Copy the template in [community.md](references/community.md) and add your entry under `已收录项目`. For corrections, edit the existing entry.
2. Include your relationship to the project, who benefits, when to skip it, a primary source and a reproducible test.
3. [Open a pull request](https://github.com/Hyzenciaga/agent-management-tool-advisor/compare). Leave out credentials, private code and personal chat logs.

Once merged, the project is available for consideration to users who update their copy. Recommendations depend on the task and evidence. GitHub stars and authorship carry no extra weight.

[MIT License](LICENSE)

<sub>Hits.sh counts badge requests across both languages from the day the counter was added. Caching and repeat visits can affect the total.</sub>
