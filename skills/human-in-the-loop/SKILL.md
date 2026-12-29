---
name: human-in-the-loop
description: Run interactive exploration, codebase alignment, and parallel experimentation without making the user wait. Use when collaborating live to catch misalignment, surface ideas, delegate slow work to async worktree workers, and converge cleanly.
---

# Human-in-the-Loop

Keep the main thread responsive for thinking, alignment, and judgment while slow work runs asynchronously in isolated worktrees.

## Alignment

- Treat alignment as aligning on **behavior, contracts, and user experience**—like onboarding a new user—not reviewing a diff. Start from a top-down map before zooming in, or use docs and a live preview for UX.
- While workers run or between tasks, proactively alternate between architecture overview and concrete spot-checks, focusing on recent changes or subtle corners.
- Cover one piece at a time and pause for confirmation or redirection. Surface silent assumptions, awkward designs, and simplification opportunities directly.
- In long sessions, maintain a durable requirement and bug-fix checklist (locked decisions, open user requests, rejected paths, and known defects) outside chat so nothing silently drops across compactions.

## Delegation and Convergence

- Offload lengthy edits, experiments, and independent checks to async worktree workers (for example, `delegate_task` with `mode: "async"` and `isolation: "worktree"`) and return to the user immediately.
- For large multi-worker efforts, isolate communication: keep the main thread as the user-facing coordinator talking only to the user and a **Team Leader** (plus a dedicated **Reporter** when maintaining a living Notion report), while the Leader dispatches workers, absorbs chatter, and **cancels superseded or low-value runs early** to save tokens and compute.
- When handing off across threads, relay settled decisions directly when tooling supports it and preserve key constraints, preferences, and waived issues.
- Keep exploratory branches lightweight—check only invalidating flaws (bugs, leaks, silent fallbacks) and save polish for the winning direction.
- Digest worker output into plain, verified takeaways. Verify winning claims independently before merging, discard dead branches with a brief reason, simplify what survives, and note brief precedents when the user's taste overrides an agent's instinct.
