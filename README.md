# Agent Management Tool Advisor

[![English](.github/badges/en.svg)](README.md) [![简体中文](.github/badges/zh.svg)](README.zh-CN.md)

**Let your agent use your project and primary development environment to recommend a setup, compare tools or plan a custom integration.**

Advisor includes two research guides so your agent can start with the relevant facts and check only the gaps that matter to your setup.

- **[Development environments and APIs](references/runtime.md)** — Codex, Antigravity, Claude Code, Claude Desktop and DeepSeek Harness. Compare CLI, chat, desktop and SDK behavior, including when queued messages arrive, which context survives, who approves actions and how results get back.
- **[Management tools and open-source projects](references/choices.md)** — [Orca](https://github.com/stablyai/orca) and 24 alternatives or companion projects, including [T3 Code](https://github.com/pingdotgg/t3code) and [Multica](https://github.com/multica-ai/multica). Check what each can connect to, where it helps and what it cannot preserve.

For a code review, calling a model, seeing uncommitted changes and sending feedback to the original conversation are three separate capabilities. If no tool covers the handoff, Advisor can outline which interfaces to reuse, what to build and how to test it.

> Use this project and any relevant context you already have to recommend a setup. Only ask if the answer would change your recommendation.

## Quick Start

For clients that load project skills, choose either method below. For Claude Desktop chat or Cowork, skip to [desktop installation](#claude-desktop).

### 1. Run a command

From your project root, run this with Node.js and npm installed.

```sh
npx skills add Hyzenciaga/agent-management-tool-advisor
```

If the [Skills CLI](https://github.com/vercel-labs/skills) prompts you, choose your coding assistant and project scope. To target Claude Code explicitly, append `-a claude-code`. Verify the installation paths below.

### 2. Ask your AI to install it

Paste this into a coding assistant that can access GitHub and write to your project.

```text
Install the skill from https://github.com/Hyzenciaga/agent-management-tool-advisor for your current client in this project only, preserve any existing local edits, then verify SKILL.md and references/ and show me how to invoke it.
```

### Claude Desktop

**Chat and Cowork** — [Download the repository](https://github.com/Hyzenciaga/agent-management-tool-advisor/archive/refs/heads/main.zip), extract it and remove the folder’s `-main` suffix. Zip the entire folder containing `SKILL.md`, `references/` and `agents/`. Use Plugins → Add → Upload plugin, or Customize → Skills in the older interface. Check that the skill is enabled. [Claude’s guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) covers code execution, file creation and organization settings.

**Code** — Follow the Claude Code project instructions and check the machine and directory that run the session. Uploading a chat skill does not give it access to your folders.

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

### Check the installation

Look for `agent-management-tool-advisor/SKILL.md` and the adjacent `references/` directory under `.agents/skills/` for Codex, Antigravity and DSH Web, or `.claude/skills/` for Claude Code. If you prefer a manual install, copy the [downloaded repository](https://github.com/Hyzenciaga/agent-management-tool-advisor/archive/refs/heads/main.zip) into that location after extracting it and removing the `-main` suffix from the folder name.

The [decision rules](SKILL.md), [client notes](references/native.md) and [comparison tables](references/choices.md) are in Chinese. You can ask for your recommendation in English.

The optional [agents/openai.yaml](agents/openai.yaml) sets the display name, short description and suggested prompt in OpenAI clients. The selection rules live in [SKILL.md](SKILL.md).

## Recommend a project

Built something that saves a step? Tried a tool that filled a gap? Both authors and users are welcome to submit a pull request.

1. Copy the template in [community.md](references/community.md) and add your entry under `已收录项目`. For corrections, edit the existing entry.
2. Include your relationship to the project, who benefits, when to skip it, a primary source and a reproducible test.
3. [Open a pull request](https://github.com/Hyzenciaga/agent-management-tool-advisor/compare). Leave out credentials, private code and personal chat logs.

Once merged, the project is available for consideration to users who update their copy. Recommendations depend on the task and evidence. GitHub stars and authorship carry no extra weight.

[MIT License](LICENSE)
