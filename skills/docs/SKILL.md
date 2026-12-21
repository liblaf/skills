---
name: docs
description: Write or rewrite living software documentation (README, Diátaxis docs sites, tutorials, how-to guides, reference, and explanation). Use when creating, restructuring, or improving project documentation for users installing, running, or looking up the software, rather than progress reports or slides.
---

# Documentation

Write for a tired, first-time reader installing, using, or looking up the project. Read live source and official docs directly; skip outline approval for small edits.

## Principles

- **Separate docs from verification**: Never leak test-harness scaffolding, synthetic setup, debug flags, or internal notes onto published pages; verify privately against the current local build.
- **Structure for understanding**: For a docs site, organize around [Diátaxis](https://diataxis.fr/) (tutorials, how-to guides, reference, explanation) in the order readers build understanding—payoff before machinery, one concept at a time (2–4 core concepts), clear separation between rules and arbitrary examples, and self-contained how-tos.
- **Document HEAD and real workflows**: Write for the next release without legacy hedges (leave history to tags and changelogs). Show normal package-manager installs and realistic, domain-authentic examples.
- **Style and craft**: Follow the [Google Developer Documentation Style Guide](https://developers.google.com/style) (conversational yet concise tone, active voice, present tense, second person, sentence-case headings, descriptive links). Prefer native Markdown that renders cleanly on GitHub and package registries, keep commands copy-pasteable (no leading `$`), label snippets clearly, and orient readers around figures.
- **Review**: For major rewrites, run a fresh-context pass matching the target reader; offer a live preview when iterating on a docs site.

## Reference Examples

- **Docs**: [JAX](https://docs.jax.dev/en/latest/) (large numerical framework), [NVIDIA Warp](https://nvidia.github.io/warp/stable/) (GPU simulation and gallery), [Equinox](https://docs.kidger.site/equinox/) / [jaxtyping](https://docs.kidger.site/jaxtyping/) / [Wadler–Lindig](https://docs.kidger.site/wadler_lindig/) (focused to tiny libraries), [attrs](https://www.attrs.org/en/stable/) ("Why not…" comparisons), [wrapt](https://wrapt.readthedocs.io/en/master/) (deep conceptual internals).
- **README**: [LobeHub](https://github.com/lobehub/lobehub) (visual app showcase), [Azure Serverless Chat](https://github.com/Azure-Samples/serverless-chat-langchainjs) (architecture sample), [Socialify](https://github.com/wei/socialify) (self-demonstrating utility), [Hono](https://github.com/honojs/hono) (minimal library), [NVIDIA Warp](https://github.com/NVIDIA/warp) (simulation visual, quickstart, citation), [JAX](https://github.com/jax-ml/jax) (code-first scientific library).
