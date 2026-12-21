---
name: docs
description: Write or rewrite living software documentation (README, Diátaxis docs sites, tutorials, how-to guides, reference, and explanation). Use when creating, restructuring, or improving project documentation for users who install, run, or look up the software, rather than progress reports or slides.
---

# Documentation

Write so a tired, first-time reader installing, using, or looking up the project understands on the first pass. Read the live repository source and official docs directly; do not require outline approval for small edits.

## Write for Humans, Not Checkers

Keep documentation strictly separate from the script you use to test it. Verification scaffolding stays in your temporary test harness, never on the published page.

- Omit shell-script artifacts that real readers never run: `cat` just to view a file, `printf '...\n...'` to write multi-line files, `unset DEBUG` or stray environment resets, frozen-lockfile tangents, synthetic local bare remotes (such as `--initial-branch=main` or `git remote set-head origin main`), and internal QA or prior-edit notes.
- Put only what the target reader needs on the page. Cut tangential caveats, debug flags, and examples that do not serve the page's goal.

## Structure for Reader Understanding (Deep Quality)

For a full docs site, follow [Diátaxis](https://diataxis.fr/) with the five top-level tabs (`Home`, `Tutorials`, `How-to Guides`, `Reference`, `Explanation`). Treat section names as a starting point, not the goal—optimize for the order in which a reader builds understanding:

1. **Payoff before machinery**: Show what changes for the reader before introducing internals, config classes, or edge cases.
2. **One new concept at a time**: Anchor the reader on a small, stable mental model (2–4 core concepts) before layering details.
3. **Separate rules from conventions and examples**: Make clear what is strictly required versus an arbitrary choice in the example (so readers never guess whether a folder name or filename is mandatory).
4. **Make every how-to self-contained**: A reader landing from search must be able to finish the task starting from what they actually have, without variables or filenames carried over from the tutorial.

## Current Workspace, Real Workflows

- **Document HEAD only**: Repository docs ship with the next release. Do not anchor prose or install steps to an older published release, and do not add legacy-version compatibility notes, fallback flags, or "unreleased" hedges (leave history to tags and the changelog).
- **Install like a user**: Show normal package-manager commands (such as `uv add <package>`), not cloning the repository. Verify installation and examples against a **locally built wheel**, never a stale registry release.
- **Realistic examples**: Use domain-authentic examples rather than placeholders like `acme` or `foo`. When a setting changes behavior, show each mode clearly.

## Style and Formatting

- Follow the [Google Developer Documentation Style Guide](https://developers.google.com/style): direct, conversational tone; active voice; present tense; second person (`you`); sentence-case headings; and descriptive link text.
- Follow mainstream ecosystem conventions; do not invent quirky idioms (such as `$ Bash` block titles).
- Avoid custom CSS or styling hacks unless explicitly requested; use native Markdown and static-site features. Keep `README.md` readable on GitHub and PyPI, where fenced-block `title="..."` attributes are ignored.
- Write runnable commands as plain `bash` blocks without leading `$` prompts so they copy cleanly.
- Show file contents directly in labeled code blocks (`title="path/to/file"`, plus a brief prose path in `README.md`).
- Clearly separate commands from output blocks (`title="Output"`), and summarize simple comparisons in prose or a table instead of stacking unlabeled outputs.
- When including a diagram or figure, reference it in prose and briefly explain what to look for.

## Review Before Finishing

1. Run functional checks privately (build, links, lint, and runnable examples against a local wheel) without letting test workarounds leak back into prose.
2. For full rewrites, have a **fresh-context reader** (with no prior thread context, matching the target audience) read the draft and flag unexplained jargon, hidden prerequisites, harness leakage, or awkward reading order.
3. Offer a live preview link when iterating on a docs site locally, and keep the chat summary free of passing-check boilerplate.

## Reference Examples

Match the closest exemplar when choosing structure, tone, or layout:

- **Docs**: [JAX](https://docs.jax.dev/en/latest/) (large numerical framework), [NVIDIA Warp](https://nvidia.github.io/warp/stable/) (GPU simulation and example gallery), [Equinox](https://docs.kidger.site/equinox/) / [jaxtyping](https://docs.kidger.site/jaxtyping/) / [Wadler–Lindig](https://docs.kidger.site/wadler_lindig/) (focused to tiny libraries), [attrs](https://www.attrs.org/en/stable/) ("Why not…" comparisons and examples), [wrapt](https://wrapt.readthedocs.io/en/master/) (deep conceptual internals).
- **README**: [LobeHub](https://github.com/lobehub/lobehub) (visual app showcase), [Azure Serverless Chat](https://github.com/Azure-Samples/serverless-chat-langchainjs) (architecture sample with admonitions), [Socialify](https://github.com/wei/socialify) (self-demonstrating utility), [Hono](https://github.com/honojs/hono) (minimal library), [NVIDIA Warp](https://github.com/NVIDIA/warp) (simulation visual, quickstart, and citation), [JAX](https://github.com/jax-ml/jax) (code-first scientific library).
