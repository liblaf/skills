# liblaf/skills

Five [Agent Skills](https://agentskills.io/) for agent workflows, documentation, reports, and readable Python.

| Skill                                                            | How it works                                                                                                                                             |
| ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`human-in-the-loop`](skills/human-in-the-loop/SKILL.md)         | **Decide as you go.** Discuss trade-offs with your agent while background workers test alternatives. Choose what to keep as results come in.             |
| [`human-out-of-the-loop`](skills/human-out-of-the-loop/SKILL.md) | **Review when you return.** Agree on a goal, limits, and how to judge results. The agent runs experiments and records what worked, what failed, and why. |
| [`docs`](skills/docs/SKILL.md)                                   | **Write for humans.** Structure READMEs and Diátaxis docs for reader understanding, separate from the scripts used to verify them.                       |
| [`report`](skills/report/SKILL.md)                               | **Tailor to the audience.** Build recurring updates, project overviews, and slides with honest visuals and zero leaked internal QA noise.                |
| [`python`](skills/python/SKILL.md)                               | **Fill the linter gaps.** Apply readable typing, structured data modeling, and minimal tooling conventions beyond `ruff` and `ty`.                       |

## Get started

Run the [Skills CLI](https://github.com/vercel-labs/skills) from your project directory. You'll need Git and Node.js 22.20 or later.

```sh
npx skills add liblaf/skills
```

To install just the interactive workflow, add `--skill human-in-the-loop`.

> [!NOTE]
> Parallel experiments require an agent that can run background tasks in separate Git worktrees.

## One task, two workflows

In [Codex CLI](https://developers.openai.com/codex/skills/), type `$` to select a skill. Here are two ways to tackle a slow test suite.

```text
$human-in-the-loop Ask a background worker to find the slowest tests
while you walk me through the shared fixtures. Let's use the timings
to choose the first change together.
```

```text
$human-out-of-the-loop Spend up to 30 minutes speeding up the test suite.
Compare median runtime over three full runs before and after each change.
Keep all tests and assertions intact. Report timings and rejected ideas.
Don't push or merge.
```

> [!TIP]
> For a subjective task like choosing a layout, ask the agent to save side-by-side screenshots at the same viewport size and leave the branches unmerged for review.

## Optional rules

The installer skips [`rules/`](rules/). Adapt either file for your own agent instructions.

- [Engineering and communication principles](rules/principles.md) cover how to prioritize work, simplify code, and explain decisions.
- [Notion instructions](rules/notion.md) describe how to manage shared memory and documents. Replace the guide link and workspace references with your own.
