# Agent Management Tool Advisor

[![English](.github/badges/en.svg)](README.md) [![简体中文](.github/badges/zh.svg)](README.zh-CN.md)

**Choose an agent management tool that fits your projects, subscriptions and devices.**

Agent Management Tool Advisor helps you compare [Orca](https://github.com/stablyai/orca), [T3 Code](https://github.com/pingdotgg/t3code), [Multica](https://github.com/multica-ai/multica) and other tools. Tell it which AI services you subscribe to, how your agents divide work across projects, and which machines you need to access remotely. It recommends a setup, explains the trade-offs and gives you a task to test it on.

If your existing tools cover the job, Advisor shows you how to use them. If you need a custom tool, it outlines what your coding agent can reuse, which APIs to connect and what to build and test.

## Quick Start

Choose one installation method.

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

## Try it

| Client | Invoke |
| --- | --- |
| Codex CLI / IDE | `$agent-management-tool-advisor` |
| Claude Code | `/agent-management-tool-advisor` |
| Antigravity / DSH Web | `/agent-management-tool-advisor` |

After invoking the skill, describe a task and a constraint.

> I use Claude Code on a laptop that stays awake. I sometimes need to approve a task from my phone over lunch. Can I do that with my current setup? Give me one way to test it.

Advisor can recommend **keeping your current setup**. It only gives advice. It won’t install the tools it recommends or launch additional agents.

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
