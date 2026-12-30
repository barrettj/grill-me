---
name: grill-with-docs
description: "Run a relentless design-tree interview (Matt Pocock v1.3.2 + SCR-539 card refinements) while actively building GLOSSARY.md / GLOSSARY-MAP.md and sparing Architecture Decision Records (docs/adr/). Use when the captain invokes /grill-with-docs or asks to grill a plan or design and capture glossary/ADR docs."
---

# Grill with Docs (Infinitary edition — Docs Mode)

*Adapted from `mattpocock/skills` v1.3.2 (`grill-with-docs`, `grilling`, and `domain-modeling`, MIT License, Copyright (c) 2026 Matt Pocock; `https://github.com/mattpocock/skills/tree/v1.3.2`) with the captain's approved card refinements from `SCR-539`.*

Combine two disciplines in one Infinitary interview flow:
1. **Relentless design-tree grilling** — follow every card layout, grouping, option-box hit-target, low-stakes default vs. required consequential pick, fresh-context fact lookup, card-ID, and direct-handoff rule in the companion `grill-me` skill (`../grill-me/SKILL.md`).
2. **Active domain modeling** — challenge overloaded terms, check claims against existing docs and code, invent concrete edge-case scenarios to settle disagreements, capture settled project terms as they emerge, and offer Architecture Decision Records sparingly.

## Authorization Boundary for Writing Docs

- **Read-only planning or answer tasks:** Do **not** write or edit files in the project repository. Show the proposed glossary entries and draft ADRs directly on the interview and recap cards (inside `<details>` when long) so the captain can review them.
- **Authorized build tasks (e.g., on an approved task branch):** Write or update `GLOSSARY.md` (or `GLOSSARY-MAP.md` + per-context glossaries) and `docs/adr/NNNN-*.md` directly in the task's worktree as terms and decisions crystallize.

## File Structure and Lazy Creation

Most repos have a single domain context:

```text
/
├── GLOSSARY.md
├── docs/
│   └── adr/
│       ├── 0001-event-sourced-orders.md
│       └── 0002-postgres-for-write-model.md
└── src/
```

If a project spans multiple bounded contexts and uses `GLOSSARY-MAP.md` at the root, the map points to each context's `GLOSSARY.md` and `docs/adr/`, while root `docs/adr/` holds system-wide decisions.

**Create files lazily:** only when there is something concrete to write. If no `GLOSSARY.md` exists, create one when the first term is resolved. If no `docs/adr/` exists, create it only when the first ADR is warranted.

## Active Domain Modeling During the Interview

Before Round 1 (using direct reads or a fresh-context read-only subagent), read any existing `GLOSSARY.md`, `GLOSSARY-MAP.md`, and `docs/adr/` files so you never ask for facts already documented.

During each frontier round:
- **Challenge against the glossary:** When the captain uses a term that conflicts with existing language in `GLOSSARY.md`, surface the conflict directly on the next frontier card ("Your glossary defines 'cancellation' as X, but you seem to mean Y. Which is it?").
- **Sharpen fuzzy language:** When a term is vague or overloaded, propose concrete canonical terms ("You said 'account': do you mean Customer or User?").
- **Probe with concrete scenarios:** Invent concrete edge-case examples that expose hidden disagreements and force precise boundaries between concepts.
- **Cross-reference with code:** Check whether the codebase agrees with stated behavior and put any contradiction into the frontier.
- **Capture settled terms as they emerge:** Format every glossary entry using `references/GLOSSARY-FORMAT.md`. Keep `GLOSSARY.md` strictly about domain terms — devoid of implementation details, specs, or scratch notes.
- **Offer ADRs sparingly (3-part test):** Only propose an ADR when **all three** are true:
  1. **Hard to reverse** — changing course later carries real cost.
  2. **Surprising without context** — a future reader will ask "why did they do it this way?"
  3. **Result of a real trade-off** — genuine alternatives existed and one was chosen for specific reasons.

  Skip ADRs for minor or easily reversible choices (such as spacing or naming tweaks). Format every ADR using `references/ADR-FORMAT.md`.

## Finishing (Direct Handoff, No Extra Confirmation Stop)

When the frontier is empty, drop `--asking` and `--continues`, pass `--answering`, and hand off directly (no extra confirmation stop):
- In the open text, give the short recap of settled decisions (plus any glossary terms or ADRs drafted/written) or the ready `Approve and build` plan card.
- Fold the underlying reasons, full draft ADR text, and glossary-map details into `<details>`.
