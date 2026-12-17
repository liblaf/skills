---
name: human-out-of-the-loop
description: Drive exploratory experiments, iterative optimization, and multi-branch convergence autonomously while the user is away. Use for unattended or overnight runs (often with `/goal`) where agents iterate within agreed boundaries and hand back a clean, auditable state.
---

# Human-out-of-the-Loop

Make measurable, auditable progress while the user is away without letting code, branches, or assumptions drift out of control.

## Before Starting

Lock three things before the user steps away:

- **Goal**: What question to answer or outcome to reach.
- **Evaluation mode**: Either an objective external metric or test (never a self-grading proxy or mock), or, when the goal is still fuzzy, the diagnostic artifacts and visuals the user needs to judge candidates upon return.
- **Boundaries**: Scope, compute or time budget, and actions that require human approval (such as merging or external side effects).

Once approved, proceed autonomously on reversible work without blocking on the user.

## Autonomous Loop

Before each round, revisit the goal and choose the simplest test that could change the next key decision. If a side issue neither affects that decision nor blocks required work, log it and move on.

- **Clear metric (converge)**: Iterate through hypotheses, serially or across parallel isolated worktrees (`delegate_task` with `isolation: "worktree"`), against the baseline. Keep only demonstrable wins, discard failed attempts cleanly, and periodically simplify surviving code so bloat and silent fallbacks do not accumulate.
- **Fuzzy goal (map the space)**: Do not invent a proxy metric to auto-select a winner. Explore a small set of genuinely distinct hypotheses across isolated worktrees, surface where each approach breaks down, and save concrete, comparable artifacts (plots, renderings, traces, failure cases) so the user can judge directly. Keep candidate branches unmerged until the user chooses a direction.
- **Decision trail**: Maintain a compact local log (what was tried, why, observed evidence, and status) so later iterations and the returning user can audit the trajectory without reading raw logs.

## Submission and Review

Model verification as paper submission and peer review rather than open-ended review-and-improve loops:

- **Submission**: Package each candidate as a short claim plus raw evidence (metrics, plots, renderings, worst-case failures) rather than prose summaries alone.
- **Fresh-context review**: Review in a clean context using the raw evidence and any recorded user taste precedents (concrete past accept/reject examples). Judge only validity (bugs, data leaks, silent fallbacks, proxy gaming) and significance (real progress or insight over baseline); ignore style or polish nitpicks on prototypes.
- **Bounded verdicts**: Issue one of three calls: `Accept`, `Revise once` (at most one pass for 1 to 2 concrete flaws), or `Reject and pivot` (drop dead work, log why, and try a different hypothesis or stop early on diminishing returns).
- **Human as area chair**: When the goal is fuzzy, maintain a tight shortlist of at most 2 to 3 genuinely distinct finalists. Desk-reject broken attempts and prune dominated or near-duplicate variants as you go so decisions do not pile up; present each finalist's strongest point, biggest weakness, and a recommended pick for the user to decide.

## Returning Handoff

- Rebuild the picture from live repository state (files, git history, experiment outputs, and the decision trail), not from conversation memory alone.
- Deliver a plain, context-complete briefing covering surviving submissions (strongest point, biggest weakness, and side-by-side evidence), rejected directions, and the specific calls waiting on the user.
- When the user overrides a reviewer's judgment, record that brief precedent to calibrate future reviews.
