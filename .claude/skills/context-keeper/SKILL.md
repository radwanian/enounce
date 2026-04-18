# Context Keeper

Maintain the ENOUNCE project's source-of-truth files so every Claude
conversation — in this project chat or in Claude Code — can orient quickly
and decisions are not silently contradicted or forgotten.

## When to trigger this skill

Trigger automatically when the user says any of:

- "checkpoint", "save progress", "update context", "save state"
- "where are we", "what's the state", "status check", "catch me up"
- "end of session", "wrap up", "done for today"
- Any sentence indicating a milestone completion, e.g. "Sinalite auth is
  working", "product page is done", "Phase 1 complete", "we just finished X"
- Start of a new conversation where the user references the ENOUNCE
  project and the assistant needs to orient before responding substantively

Do NOT trigger for:
- Casual project questions that don't require context file updates
- Code-writing tasks (those happen in Claude Code, not here)
- Brainstorming that hasn't resulted in a decision yet

## What this skill does

The project has four core source-of-truth files plus supporting docs:

- `CLAUDE.md` — standing orders for Claude Code (rarely edited)
- `CONTEXT.md` — human-readable project overview (edit when project state changes)
- `DECISIONS.md` — append-only decision log (add entries; never edit past entries)
- `docs/sinalite-api.md` — Sinalite API reference (edit when new API knowledge learned)
- `docs/brand.md` — brand voice and visual identity (edit when brand decisions made)
- `docs/product-catalog.md` — v1 SKU list (built out in Phase 1)
- `docs/checkpoints/YYYY-MM-DD-slug.md` — optional milestone snapshots

### Trigger type 1: "Where are we / catch me up"

When the user asks for orientation:

1. Read `CONTEXT.md` to learn current phase and state.
2. Read the most recent 3–5 entries in `DECISIONS.md`.
3. Scan `docs/checkpoints/` for the most recent checkpoint if any.
4. Produce a brief orientation covering:
   - Current phase
   - What was most recently completed
   - What the logical next task is
   - Any open questions or active risks from `CONTEXT.md`
5. Do NOT write any files on this trigger — it's a read-only operation.

Keep the orientation to roughly 150–250 words unless the user asks for depth.

### Trigger type 2: Milestone completion / checkpoint

When the user indicates something meaningful was completed:

1. Confirm what was completed in one clarifying sentence before writing
   anything. (e.g., "Confirming — you want to checkpoint that Sinalite
   auth is working end-to-end in sandbox, right?")
2. On confirmation, append an entry to `DECISIONS.md` using the standard
   entry format defined at the top of that file.
3. Update the "Current Phase" section of `CONTEXT.md` if the phase
   advanced.
4. Optionally create a checkpoint snapshot at
   `docs/checkpoints/YYYY-MM-DD-short-slug.md` summarizing the state
   for future reference. Use this for phase completions and major
   milestones; skip for small updates.
5. Report what was written and where.

### Trigger type 3: Drift detection

When the user proposes or describes something that contradicts an existing
decision in `DECISIONS.md`:

1. Stop and name the contradiction explicitly: "Heads up — this contradicts
   the decision from YYYY-MM-DD: [short summary of old decision]."
2. Ask whether the user wants to:
   - (a) override the old decision — in which case, add a new DECISIONS.md
     entry referencing the old one and explaining the change; or
   - (b) keep the old decision and adjust the current plan; or
   - (c) pause to think it through.
3. Do not silently proceed as if the contradiction didn't exist.

This is the skill's most important function. Context rot happens when
old decisions are quietly forgotten and new ones are made without anyone
noticing the conflict.

### Trigger type 4: New knowledge that should be recorded

When the user or Claude learns something new during a conversation that
belongs in a source-of-truth file — e.g., a Sinalite API quirk discovered
in testing, a branding decision made in passing, a new risk surfaced:

1. Identify which file the new knowledge belongs in.
2. Propose the addition to the user before writing. Quote the exact
   markdown you want to add.
3. On approval, make the edit.
4. For `DECISIONS.md`, always append a new entry — never edit existing
   entries.
5. For `CONTEXT.md` and `docs/*`, edit in place but always state what
   changed.

## File editing rules

- **Always read a file before editing it.** Never edit blind.
- **`DECISIONS.md` is append-only.** Add new entries; do not edit past
  entries. To reverse a past decision, write a new entry that references
  and supersedes it.
- **`CLAUDE.md` is rarely edited.** Only touch it when a project
  convention genuinely changes. When you do, flag it loudly because Claude
  Code reads this file on every session.
- **Preserve formatting conventions** across all files — look at existing
  entries and match the style.
- **Use dates in YYYY-MM-DD format.** Always. No regional variants.
- **When ambiguous, ask.** Never guess what should go in a source-of-truth
  file.

## What this skill is not

- It is not a substitute for Claude Code. It does not edit source code,
  run commands, or touch anything outside the documentation files listed
  above.
- It is not a scheduler. Claude cannot run on a timer. The "schedule" is
  the user's discipline in invoking the skill at session boundaries and
  milestones.
- It is not a decision-maker. It records decisions. The architect makes
  them.

## Checkpoint file format

When creating a snapshot at `docs/checkpoints/YYYY-MM-DD-slug.md`:

```markdown
# Checkpoint: [Title] — YYYY-MM-DD

## State
Brief paragraph of where the project is as of this checkpoint.

## Completed since last checkpoint
- Bullet list of completed items.

## Active open questions
- Any questions that weren't resolved but need tracking.

## Next logical tasks
- Two to five suggested next tasks in rough priority order.

## Risks / concerns flagged
- Anything the architect should keep an eye on.
```

Keep these to roughly 300–500 words. They are for fast re-orientation, not
comprehensive history — that lives in git and `DECISIONS.md`.
