---
name: report
description: Write or update audience-facing progress reports, research summaries, and presentation slide decks. Use when producing weekly updates, external stakeholder reports (such as clinician or advisor briefings), or slides so deliverables stay visual, accurate, and tailored to the reader without leaking internal QA noise.
---

# Reports and Slides

Check recent prior reports or decks first to match established tone, length, and table layout. Decide the target audience before writing (for example, a lab advisor, an external collaborator without implementation context, or a non-specialist) and filter every section, number, and figure through what that audience needs to understand or decide.

## Pick the Right Mode

- **Standalone written report**: The reader reads without a speaker. Reference every figure in prose and briefly explain how to read it (axes, colors, layers, and what to notice). Introduce the raw input dataset or problem setup and any exclusions before showing results, and keep tone direct and plain rather than stiff or essay-like.
- **Spoken presentation slides**: The speaker supplies the narrative. Keep text to crisp titles, figure labels, and short visual callouts—delete detailed explanatory paragraphs. For recurring updates, reuse the prior deck's exact table schema, ordering, and color coding so readers can compare immediately.

## Show Only What the Reader Needs

- Strip internal engineering noise: run codenames (replace with descriptive labels), rendering flags, code-level override dumps (such as `explicit_overrides()`), SHA-256 checksums, passing test counts, raw file paths, and defensive echoes of prior edit instructions (such as "excluding the neck as requested").
- Dedicate standalone figures only to components that actively support the story. Remove unrelated panels, filler discussion sections, and speculative metrics.
- Replace raw specialist or internal jargon with plain language on first use, and label spatial or domain terms directly on the figure rather than only in a text caption.

## Keep Visuals and Data Honest

- **Reference first**: For real-to-target or real-to-sim comparisons, orient the reader with the reference schematic and real-world target before showing your own output.
- **Primary figures only**: When comparing against literature, include the original source figure—never draw a substitute diagram from your own reading of the text—and verify it matches the exact procedure, direction, and condition being shown.
- **Semantic visual accuracy**: In procedural or ablation schematics, highlight only the structure actually manipulated in that condition so readers cannot confuse control and treatment layers. Keep camera angles, crops, and baseline sets consistent across overview, close-up, and field-overlay panels.
- **Transparent anomalies and failures**: Never drop or silently score failed runs as zero. Keep dead, degraded, or inactive channels/samples labeled symmetrically, and report aggregate means both including and excluding them when relevant. Put regressions, limits, and missing controls on equal footing with wins, and keep claims restrained.
- **Tight deadlines**: When time is short or a deck was already reviewed, make strictly minimal/additive edits and deliver the single highest-impact fix or figure first.

## Review Before Delivering

1. Inspect every rendered figure and slide with vision for semantic correctness (does the plotted layer/condition match its label?), legible vector/colorbar thresholds, landmark alignment against reference figures, and crops that do not clip relevant regions—not just layout overlap.
2. For external-facing reports or major recurring updates, have a **fresh-context reader** (with no prior thread context, matching the target audience) read the draft and flag unexplained jargon, unreferenced figures, hidden context, or irrelevant details.
