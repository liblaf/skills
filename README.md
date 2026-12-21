# liblaf/skills

Minimal, opinionated [Agent Skills](https://agentskills.io/) and optional rules for coding agents—covering interactive and unattended workflows, software documentation, audience-facing reports, and readable Python.

## Install

Install with the [Skills CLI](https://github.com/vercel-labs/skills) (requires Git and Node.js 22.20 or later):

```bash
# Install into the current project
npx skills add liblaf/skills

# Install a single skill (add -g for a user-wide install)
npx skills add liblaf/skills --skill docs
```

> [!NOTE]
> `human-in-the-loop` and `human-out-of-the-loop` work best with an agent that can run background tasks in separate Git worktrees.

## Skills

| Skill                                                            | Use it when                                                                                                                      |
| ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| [`human-in-the-loop`](skills/human-in-the-loop/SKILL.md)         | Collaborating live—stay in the main thread for alignment and judgment while async worktree workers test changes.                 |
| [`human-out-of-the-loop`](skills/human-out-of-the-loop/SKILL.md) | Running unattended or overnight—agree on a goal, metric, and boundaries upfront, then review an auditable handoff on return.     |
| [`docs`](skills/docs/SKILL.md)                                   | Writing living software docs (READMEs and Diátaxis sites) for users installing, running, or looking up a project.                |
| [`report`](skills/report/SKILL.md)                               | Producing recurring updates (weekly Notion notes or slides) or cold-start project overviews for unfamiliar audiences.            |
| [`python`](skills/python/SKILL.md)                               | Writing or configuring Python beyond `ruff` and `ty`—structured models, readable inline typing, and minimal tooling conventions. |

## Usage

Compatible agents (such as Claude Code, Codex, Cursor, and OpenCode) load a matching skill automatically from its description, or you can name one directly in your prompt.

For example, two ways to speed up a slow test suite:

```text
Use human-in-the-loop: have a background worker profile the slowest tests
while you walk me through the shared fixtures so we can pick the first change.
```

```text
Use human-out-of-the-loop: spend up to 30 minutes speeding up the test suite.
Compare median runtime over three full runs before and after each change,
keep all assertions intact, log rejected ideas, and leave branches unmerged.
```

> [!TIP]
> For subjective tasks such as choosing a layout, ask the agent to save comparable screenshots at the same viewport size and leave candidate branches unmerged for review.

## Optional rules

The Skills CLI skips [`rules/`](rules/). Copy or adapt either file into your global agent instructions (such as `AGENTS.md` or `CLAUDE.md`):

- [Engineering and communication principles](rules/principles.md) — everyday engineering judgment and concise, decision-ready thread replies.
- [Notion instructions](rules/notion.md) — shared memory and workspace conventions via Notion MCP. Replace the Agent Operating Guide link with your own.
