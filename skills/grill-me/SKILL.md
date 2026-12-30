---
name: grill-me
description: "Grill the captain relentlessly about a plan, decision, or idea using grouped design-tree frontier rounds on one active Infinitary --asking --continues card at a time (Matt Pocock v1.3.2 + SCR-539 card refinements). Use when the captain invokes /grill-me, wants to stress-test their thinking, or uses any 'grill' trigger phrases."
---

# Grill Me (Infinitary edition — Plain Mode)

*Adapted from `mattpocock/skills` v1.3.2 (`grilling` and `grill-me`, MIT License, Copyright (c) 2026 Matt Pocock; `https://github.com/mattpocock/skills/tree/v1.3.2`) with the captain's approved card refinements from `SCR-539`.*

Interview the captain relentlessly until you reach a complete, shared understanding. Map the problem as a **design tree**: every decision branches into the decisions that hang off it. For interviews that also build a project glossary and Architecture Decision Records, use the companion `grill-with-docs` skill in this same runbook.

## Frontier Rounds on One Active `--asking --continues` Card

Work the design tree in **rounds**:

- **Group related independent questions** whose prerequisites are already settled into the same round.
- **Defer dependent questions** whose answers depend on another question still open in this round to a later round.
- Ask the **whole current frontier in one round** on one active card at a time, passing **`--asking --continues`** (without `--continues`, clicking a footer button on Round 1 closes the task early).
- Declare **2 or 3 footer `--actions`** on every intermediate round: one `default: true` submit button (for example `Submit round 1` or `Continue`) and one Abandon action with `declines: true`.

### Finding Facts Is Your Job

Never ask the captain for a fact you can look up yourself (codebase structure, files, git history, existing docs, `infinitary-task-axi tasks`, standing directions, or tool state):

- Research facts before emitting Round 1.
- When a frontier question needs a fact from the environment or codebase, look it up yourself or **dispatch a read-only subagent with a fresh context window** to find it.
- Do not block the whole round on a running lookup: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the result; put the rest of the frontier on the card now.
- The **decisions** are the captain's; put each open decision to them and wait.

## Card Layout and Controls (Approved `SCR-539` Preferences)

Keep every round scannable and follow the captain's card wording rules alongside these layout rules:

1. **One context line per question, deeper detail folded:**
   - Open the card briefly with what is being decided and how many branches remain (fold settled decisions from prior rounds into a closed `<details>`).
   - Put each frontier question in its own `<fieldset><legend>1. &lt;Question&gt;</legend>...</fieldset>`.
   - Show **one short context line** directly under the legend. Put deeper reasoning, background, or examples inside a closed `<details>` inside that question.
2. **Option boxes, tradeoffs, and full-box hit targets:**
   - Keep each option's label and its **concrete tradeoff (gains and losses)** in a visibly grouped option box, with the tradeoff directly below the label.
   - Center each radio (or checkbox) vertically beside its label with a clear horizontal gap.
   - Make the **whole option box clickable/selectable** using a **separate hit element** bound to the input (`<label for="...">` or wrapping `<label>` that does not reuse the native `::after` / default-badge slot). Never stretch or cover the app's native `Default` recommendation badge or focus ring.
   - Leave every radio and checkbox **unpicked initially**.
3. **Defaults vs. required picks:**
   - **Low-stakes choices:** mark your recommendation with `data-inf-recommended` and **omit HTML `required`** so a blank submit accepts the recommended default in one click.
   - **Consequential choices:** add HTML **`required`** so the captain must make an explicit pick. You may still mark `data-inf-recommended` to guide the choice, without allowing a blank submit to silently accept it.
4. **Rich controls where they help:**
   - Use **picture choices** (inline SVG mockups or inspected images), **tradeoff comparison charts** (`<table data-inf-tradeoff>`), **multiple picks** (`type="checkbox"`), and **write-ins** (`data-inf-write-in` "Something else") whenever they clarify a choice faster than prose.
   - Omit "Something else" only when options are strictly exhaustive (`data-inf-options-only`).

### Reference Option-Box Markup Pattern

Use a clean grid/flex box with a dedicated hit target so the whole row is clickable while the radio stays centered and the native recommendation badge stays intact:

```html
<style>
  .grill-opt {
    position: relative;
    display: flex;
    align-items: flex-start;
    gap: 10px;
    padding: 10px 12px;
    border: 1px solid var(--line-1);
    border-radius: var(--radius-m);
    margin: 6px 0;
  }
  .grill-opt input { margin-top: 3px; position: relative; z-index: 2; }
  .grill-opt-body { flex: 1; min-width: 0; }
  .grill-opt-hit { position: absolute; inset: 0; z-index: 1; cursor: pointer; }
  .grill-opt-title { display: inline-flex; align-items: center; gap: 6px; font-weight: 600; position: relative; z-index: 2; pointer-events: none; }
  .grill-opt-tradeoff { margin: 3px 0 0; color: var(--fg-2); font-size: 0.92em; position: relative; z-index: 2; pointer-events: none; }
</style>
<div class="grill-opt">
  <input type="radio" id="q1-a" name="q1" value="a" data-inf-recommended />
  <div class="grill-opt-body">
    <label class="grill-opt-title" for="q1-a">Short option label</label>
    <p class="grill-opt-tradeoff">Gets X; gives up Y.</p>
  </div>
  <label class="grill-opt-hit" for="q1-a" aria-hidden="true"></label>
</div>
```

## Card Lifecycle and IDs Across Rounds

On each captain response, recompute the design tree (settled decisions push the frontier outward and unlock downstream questions):

- **After a footer button click (which closes that round's card):** emit the next frontier round with a **fresh card `--id` and distinct title** (for example `grill-<topic>-r2`), keeping one active card open at a time. Never reuse a closed card's `--id` with `--actions`.
- **After a thread reply while the card stayed open:** revise that **same card `--id`** in place, passing `--reply` and `--answers-message`.

## Finishing (Direct Handoff, No Extra Confirmation Stop)

The interview ends when the **frontier is empty**: every branch of the design tree has been visited and nothing consequential is left silently assumed.

Do **not** add an extra "have we reached shared understanding?" confirmation round. On the final card, **drop `--asking` and `--continues` and pass `--answering`**:

- **For buildable work:** Emit the ready `Approve and build` plan card (folding in `superpowers-writing-plans` structure — `Global Constraints`, `Interfaces`, `Review Focus`, 5-point self-review, and `parts` — with the interview's reasons folded inside `<details>`) using a **fresh card `--id` and distinct title** (for example `plan-<topic>`) after a button submission, or revising the open `--id` with `--reply` and `--answers-message` only if the captain settled the last round by thread reply.
- **For a pure decision or design answer:** Emit a short final recap note (zero actions, `--answering`, without `--asking` or `--continues`) stating the settled decisions cleanly in the open and keeping the underlying reasons folded inside `<details>`.
