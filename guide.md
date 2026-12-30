# Grill me

Adapted from `mattpocock/skills` v1.3.2 (`grilling`, `grill-me`, `grill-with-docs`, and `domain-modeling`; MIT License, Matt Pocock; `https://github.com/mattpocock/skills/tree/v1.3.2`) with the captain's approved card refinements from `SCR-539`. Zero Herdr or legacy file-based question loops.

## When to apply

Use this guide whenever the captain invokes `/grill-me` or `/grill-with-docs`, asks to be grilled, or wants a plan, decision, idea, or domain model stress-tested before building.

## Two modes, one interview flow

1. **Plain mode (`grill-me`):** Route to a planner or answer crewmate using the `grill-me` skill.
2. **Docs mode (`grill-with-docs`):** Route to a planner or answer crewmate using the `grill-with-docs` skill (which runs the same frontier interview while actively resolving domain terms into `GLOSSARY.md` / `GLOSSARY-MAP.md` and offering sparing `docs/adr/` Architecture Decision Records). Read-only tasks keep glossary and ADR drafts on cards; actual document writes happen only when authorized.

## How grilling runs in Infinitary

1. **Facts first, never asked:** The crewmate looks up codebase, file, glossary, ADR, and task-record facts (or dispatches a read-only subagent with a fresh context window) rather than asking the captain for facts it can check.
2. **Grouped frontier rounds on one active card:**
   - Group related independent frontier questions on one `--asking --continues` card; defer dependent questions to later rounds.
   - Show one context line per question and fold deeper reasoning inside each question's `<details>`.
   - Put each option's concrete tradeoff (gains and losses) below its label inside a visibly grouped, full-box clickable option (with centered radios, a clear gap, and a dedicated label hit element that never stretches the native default badge).
   - Use picture choices, tradeoff comparison charts, checkboxes, and write-ins where they help. Leave options unpicked initially.
   - **Defaults vs. required picks:** Allow skipped `data-inf-recommended` defaults (omitting `required`) **only for low-stakes choices**. **Consequential choices require an explicit pick** (`required`; `data-inf-recommended` may still guide the choice).
   - Declare 2–3 footer `--actions` (one `default: true` submit button and one Abandon action with `declines: true`). Use a fresh card `--id` and distinct title after every footer button click; revise the same `--id` (with `--reply` and `--answers-message`) only for open-card thread replies.
3. **Direct handoff when the frontier empties:** Drop `--asking` and `--continues`, pass `--answering`, and emit a short recap (with reasons folded) or the ready `Approve and build` plan card (combining with `superpowers-writing-plans` for buildable work) — with no extra confirmation stop.
