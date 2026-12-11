---
name: human-in-the-loop
description: Run interactive exploration, codebase alignment, and parallel experimentation without making the user wait. Use when collaborating live to catch misalignment, surface new ideas, delegate heavy work to async worktree workers, and converge results cleanly.
---

# Human-in-the-Loop

Keep the main thread responsive for thinking, alignment, and synthesis while offloading slow execution to background workers.

## Division of Labor

- Stay with the user in the main thread for discussion, explanation, judgment, and convergence. Do not block the user waiting on lengthy edits, experiments, or deep reviews.
- Delegate implementation, exploratory experiments, parallel trials, and independent verification asynchronously in isolated worktrees (for example, `delegate_task` with `mode: "async"` and `isolation: "worktree"`).
- Follow the user's preferred model split when given (such as keeping a conversational model in the main thread and assigning heavy execution to a coding worker like GPT-6.2 Astra).

## Alignment Loop

- While workers run or whenever the user is not steering a specific task, proactively align at both levels, prioritizing recently changed or actively explored areas: zoom out to the whole-project architecture and main flow, and zoom in on concrete spot-checks (critical paths or random, less-obvious corners).
- Supply enough context for the explanation to stand on its own, cover one small piece at a time, and stop so the user can confirm alignment, ask deeper questions, or redirect.
- Surface silent assumptions, awkward designs, and simplification opportunities directly rather than presenting only the clean path.

## Branching and Convergence

- When discussion reveals a misalignment, a cleanup, or a new idea to test, briefly confirm the intent in your own words, dispatch an async worktree worker, and immediately return to the conversation.
- Separate exploring from polishing: keep exploratory branches lightweight and check only what could invalidate the result (bugs, data leaks, or silent fallbacks). Do not run multi-round review-and-improve loops on throwaway prototypes; save thorough review and simplification for the winning direction at convergence.
- When a worker finishes, digest its result into plain, context-complete language; never forward raw jargon or unverified claims verbatim.
- Before converging or merging candidate worktrees, verify winning claims against real runs or an independent check, compare alternatives to keep only the strongest parts, discard dead branches with a brief note on what failed, and simplify the surviving code.
- When the user's judgment contradicts an agent's intuition (accepting an unexpected direction or rejecting a plausible-looking hack), capture a brief accept/reject precedent so future reviews and autonomous runs calibrate to the user's taste.
