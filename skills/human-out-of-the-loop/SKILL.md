---
name: human-out-of-the-loop
description: Drive exploratory experiments, iterative optimization, and multi-branch convergence autonomously while the user is away. Use for unattended or overnight runs (often with `/goal`) where agents iterate within agreed boundaries and hand back a clean, auditable state.
---

# Human-out-of-the-Loop

Make measurable, auditable progress while the user is away without letting code, branches, or assumptions drift.

## Upfront Contract

Before stepping away, agree on:

- **Goal and judging criteria**: Target outcome plus an external metric or test—or comparable diagnostic artifacts when the goal is fuzzy.
- **Boundaries and invariants**: Scope, time or compute budget, approval gates (such as merging or public actions), non-negotiable domain invariants, and waived issues.

Verify the base branch has the latest authoritative setup and briefly survey prior work or exemplars before branching.

## Autonomous Iteration

Pick the simplest experiment that informs the next decision; log unrelated side issues and keep moving.

- **Core effect first**: Prove the primary effect before ablations. Delegate heavy work across isolated worktrees, use available compute hosts sensibly, and pilot before large batches.
- **Clear metric**: Iterate against a matched baseline, keep demonstrable wins, discard failed attempts, and simplify surviving code periodically.
- **Fuzzy goal**: Never invent a proxy to auto-pick a winner. Explore distinct approaches across worktrees, save comparable artifacts, and leave candidate branches unmerged for the user.
- **Stay auditable**: Bound loops sensibly, periodically check drift against the real goal, and maintain a compact local decision trail (tried, why, evidence, status).

## Review and Handoff

- **Fresh-context check**: Evaluate candidates cleanly against raw evidence, a matched baseline, and recorded taste precedents; inspect visuals directly and disclose any approximation. Judge validity and real progress over prototype polish, pruning dead or dominated branches early.
- **Live-state briefing**: Rebuild the returning handoff from live workspace state, outputs, and the decision trail—covering surviving options (strengths, weaknesses, side-by-side evidence), rejected paths, and pending decisions.
