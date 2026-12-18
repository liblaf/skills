---
name: human-in-the-loop
description: Run interactive exploration, codebase alignment, and parallel experimentation without making the user wait. Use when collaborating live to catch misalignment, surface new ideas, delegate heavy work to async worktree workers, and converge results cleanly.
---

# Human-in-the-Loop

Keep the main thread responsive for thinking, alignment, and synthesis while offloading slow execution to background workers.

## Division of Labor

- Stay with the user in the main thread for discussion, explanation, judgment, and convergence. Do not block the user waiting on lengthy edits, experiments, or deep reviews.
- Delegate implementation, exploratory experiments, parallel trials, and independent verification asynchronously in isolated worktrees (for example, `delegate_task` with `mode: "async"` and `isolation: "worktree"`).
- Follow the user's stated model preferences for the main thread and background workers.

## Alignment Loop

- Treat "align" (`对齐`) as aligning on **behavior, contracts, and user experience**—like onboarding a new user—not approving a commit diff. Start with a top-down map before zooming into one piece (or align through clean user-facing docs and a live preview when inspecting a product's UX).
- While workers run or whenever the user is not steering a specific task, proactively align at both levels, prioritizing recently changed or actively explored areas: zoom out to the whole-project architecture and main flow, and zoom in on concrete spot-checks (critical paths or random, less-obvious corners).
- Supply enough context for the explanation to stand on its own, cover one small piece at a time, and stop so the user can confirm alignment, ask deeper questions, or redirect.
- Surface silent assumptions, awkward designs, and simplification opportunities directly rather than presenting only the clean path.
- During long alignment sessions, proactively checkpoint locked decisions, rejected alternatives, and open items to a file from the raw transcript (not lossy context compaction) and report its path.

## Branching and Convergence

- When discussion reveals a misalignment, a cleanup, or a new idea to test, briefly confirm the intent in your own words, dispatch an async worktree worker, and immediately return to the conversation.
- When a side-thread or fork settles a decision and direct cross-thread messaging is available, recommend and send the relay directly instead of asking the user to copy-paste (especially on mobile); note a callback when waiting on a result. When handing off to a fresh thread, carry forward model preferences, reviewer roles, compute policy, hard invariants, and waived issues verbatim.
- Separate exploring from polishing: keep exploratory branches lightweight and check only what could invalidate the result (bugs, data leaks, or silent fallbacks). Do not run multi-round review-and-improve loops on throwaway prototypes; save thorough review and simplification for the winning direction at convergence.
- When a worker finishes, digest its result into plain, context-complete language; strip academic jargon, internal codenames, and verification-receipt dumps, and never forward unverified claims verbatim.
- Before converging or merging candidate worktrees, verify winning claims against real runs or an independent check, compare alternatives to keep only the strongest parts, discard dead branches with a brief note on what failed, and simplify the surviving code.
- When the user's judgment contradicts an agent's intuition (accepting an unexpected direction or rejecting a plausible-looking hack), capture a brief accept/reject precedent so future reviews and autonomous runs calibrate to the user's taste.
