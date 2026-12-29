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

- **Never stall on user silence**: Once the upfront contract is set, execute and iterate continuously without asking permission to run exploratory probes or compute batches; pause only on the agreed approval gates.
- **Preflight before burning compute**: Assemble runs from clean defaults rather than chain-copying old scratch scripts, audit assembled code/constraints/inputs first, and smoke-test the core mechanism fast before launching long optimization runs.
- **Core effect first, subtract before adding**: Prove the primary single-case effect visually under strict constraints before scaling to multi-case sweeps or ablations. Attack the largest error first, justify why a simpler model fails before adding components, and prune unearning complexity periodically.
- **Strict constraint honesty**: Never silently relax target constraints or mix relaxed/oracle baselines with strict runs—label every control regime prominently.
- **Clear metric**: Iterate against a matched baseline, keep demonstrable wins, discard failed attempts, and simplify surviving code periodically.
- **Fuzzy goal**: Never invent a proxy to auto-pick a winner. Explore distinct approaches across worktrees, save comparable artifacts, and leave candidate branches unmerged for the user.
- **Stay auditable**: Bound loops sensibly, periodically check drift against the real goal, and maintain a compact local decision trail (tried, why, evidence, status).

## Review and Handoff

- **Fresh-context check**: Evaluate candidates cleanly against raw evidence, a matched baseline, and recorded taste precedents; inspect visuals directly and disclose any approximation. Judge validity and real progress over prototype polish, pruning dead or dominated branches early.
- **Live-state briefing**: Rebuild the returning handoff from live workspace state, outputs, and the decision trail—covering surviving options (strengths, weaknesses, side-by-side evidence), rejected paths, and pending decisions.
