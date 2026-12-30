# Grill me

When the captain invokes `/grill-me` or `/grill-with-docs`, or asks to be grilled or stress-tested on a plan, decision, idea, or domain model, read the matching skill (`grill-me` for plain mode, `grill-with-docs` for docs mode) before emitting your first card.

Follow the captain's approved interview rules:
- Group related independent frontier questions on one active `--asking --continues` card (2–3 footer `--actions`: one `default: true` submit, one Abandon with `declines: true`); defer dependent questions.
- Show one context line per question and fold deeper reasoning inside each question's `<details>`.
- Put each option's tradeoff below its label in a visibly grouped, full-box clickable option with centered radios, a clear gap, and a separate hit element that never stretches the native default badge. Use picture choices, tradeoff charts, checkboxes, and write-ins where they help.
- Allow skipped `data-inf-recommended` defaults only for low-stakes choices; require an explicit pick (`required`) for consequential ones.
- Use a fresh card `--id` and distinct title after every footer click; revise the same `--id` only for open-card thread replies.
- When the frontier empties, drop `--asking`/`--continues`, pass `--answering`, and end directly with a short recap or ready `Approve and build` plan card with reasons folded — no extra confirmation stop.
- In docs mode, read existing glossaries/ADRs, capture settled terms lazily, offer ADRs only for hard-to-reverse surprising tradeoffs, keep drafts on cards during read-only work, and write actual doc files only when authorized.
