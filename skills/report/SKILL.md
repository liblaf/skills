---
name: report
description: Write or update audience-facing progress reports, project overviews, and presentation slide decks. Use for recurring updates (weekly Notion notes or slides) and cold-start briefings for readers unfamiliar with the project, rather than chat replies or living software docs.
---

# Reports and Slides

Choose both the narrative arc and the medium before drafting, and filter every section, number, and figure through what the target audience needs to understand or decide.

## Pick Narrative and Medium

Combine one **narrative** (audience context) with one **medium** (reading mode):

- **Recurring update** (weekly Notion notes or slides): Check recent prior updates first and reuse their table schema, ordering, metric definitions, and color coding so readers compare immediately. Lead with what changed since last time, anomalies or regressions, blockers, and next steps—do not re-explain settled project background.
- **Cold-start overview** (project briefings or decks for unfamiliar readers): Assume zero prior context. Move from problem motivation and target goals, to a small mental model (2–4 core concepts) and real-world reference, to representative results, limits, and roadmap. Strip chronological version history (no "improved over last week's v3") and internal shorthand.
- **Standalone written** (Notion or written reports): The reader has no speaker. Reference every figure in prose and briefly explain how to read it (axes, colors, layers, and what to notice). Introduce the raw input dataset or problem setup and any exclusions before showing results, and keep tone direct and plain rather than stiff or essay-like.
- **Spoken slides** (presentations): The speaker supplies the narrative. Keep slides to takeaway titles, visual anchors, and short callouts—delete detailed explanatory paragraphs and move supporting detail to speaker notes or an appendix.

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
