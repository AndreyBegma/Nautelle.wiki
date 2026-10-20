# Nautelle

**One place to see, steer, approve and pay for every AI coding agent you run.**

Nautelle (formerly AgentDock) is a self-hosted control plane for Claude Code agent fleets. You
describe work in a sentence. Nautelle interviews you and turns the answer into
cards on a board. It can draw a design first. Then it runs a dedicated agent for
each card on your own machines, and that agent ships a pull request. Everything
the agents do, and everything it costs, is in one web app, in Telegram and in
the terminal you already use.

> [!TIP]
> New here? Start with **[Getting started](Getting-Started)**, then read
> **[How work flows](How-Work-Flows)**. These two pages explain everything
> else.

## Start here

| | |
|---|---|
| 🚀 **[Getting started](Getting-Started)** | Run Nautelle locally, pair a runner and connect your first project in about 15 minutes. |
| 🔁 **[How work flows](How-Work-Flows)** | The life of a piece of work, from one sentence to a merged pull request. |
| 🧩 **[Architecture](Architecture)** | The control plane, the runner, and what runs where. |

## Do the work

| | |
|---|---|
| **[Board and cards](Board-and-Cards)** | Columns, cards, dependencies, Auto-run, bulk actions and the Work page. |
| **[New work intake](New-Work-Intake)** | Turn one sentence into a card, a split or a stack. Discuss mode is covered here too. |
| **[Design and stacks](Design-and-Stacks)** | Mockups from your UI profile, reviewed with pins and approved. Staged stacks share one design. |
| **[Card workers and shipping](Card-Workers-and-Shipping)** | Run, rounds and feedback, draft PRs, CI fix rounds, auto-merge and Accept. |
| **[Fleet and orchestrator](Fleet-and-Orchestrator)** | Code Sentinel slots, the queue, approvals, the live pane and terminal attach. |

## Keep it cheap and healthy

| | |
|---|---|
| **[Token Saver](Token-Saver)** | Filtered command output, read guards, early compaction and measured savings. |
| **[Steward](Steward)** | Detects stuck agent work, applies safe fixes and escalates the rest. |
| **[Context handoff](Context-Handoff)** | A short note per card, so every new round starts in context. |
| **[Sessions, usage and budgets](Sessions-Usage-and-Budgets)** | Session trees, API-equivalent cost, usage breakdowns and budgets. |

## Reach it from anywhere

| | |
|---|---|
| **[Claude Code integration](Claude-Code-Integration)** | The plugin, MCP tools, terminal work on the board and away mode. |
| **[Telegram](Telegram)** | A bot with commands, buttons, voice notes and a Mini App. |
| **[AI assistant](AI-Assistant)** | A floating chat backed by your own LLM provider keys. |
| **[Automation](Automation)** | Skills, schedules, webhooks and the GitHub App. |

## Run it

| | |
|---|---|
| **[Installing the runner](Installing-the-Runner)** | Homebrew, npm, pairing, the service and the local security policy. |
| **[Self-hosting](Self-Hosting)** | The reference deployment and its environment variables. |
| **[Security and access](Security-and-Access)** | Accounts, roles, audit, the runner trust model and what leaves your machines. |
| **[Project settings](Project-Settings)** | Every per-project switch, coding rules included. |
| **[Contributing](Contributing)** | Repository layout, commands, conventions and CI. |
| **[Glossary](Glossary)** · **[FAQ](FAQ)** | Terms and short answers. |

## Status

Nautelle is under active development and ships from `develop` several times a
day. Orchestrator slots and card workers run **Claude Code**. Codex sessions
are listed, but Codex workers are the next milestone
([roadmap](https://github.com/AndreyBegma/Nautelle/blob/develop/docs/product/roadmap.md)).

The engineering source of truth is
[`docs/`](https://github.com/AndreyBegma/Nautelle/tree/develop/docs) in the
repository: architecture decision records (ADRs), specifications and the
architecture. Wiki pages link to the decisions they describe.
