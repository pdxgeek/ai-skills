---
name: to-tickets
description: Break a spec, plan or conversation into small vertical-slice tickets with their dependencies, and publish them to the issue tracker. Use when the user says "break this down", "split this into tickets" or "create issues for this spec".
disable-model-invocation: true
---

# To tickets

**Tracker.** Follow what the repo's `CLAUDE.md` or `AGENTS.md` says. Otherwise use GitHub
issues through `gh` when the remote is GitHub, and one file per ticket at
`.scratch/<feature>/issues/NN-slug.md` when it is not.

## Steps

1. **Gather.** Work from the conversation. When the user passes a spec path or issue,
   read all of it, comments included.
2. **Read the code** when you have not already. Use `GLOSSARY.md` terms in titles. Look
   for a small refactor that would make the feature easy, and make it the first ticket.
3. **Draft slices** by the rules below.
4. **Check with the user.** Show a numbered list with title, blocked-by and what each
   ticket delivers. Ask whether the size is right and whether each dependency is real.
   Revise until approved.
5. **Publish** in dependency order so each ticket can reference real ids. Use the
   tracker's native blocking links where it has them. Make the tickets sub-issues of the
   source issue when there is one, and leave that parent otherwise untouched.

## Slicing rules

- A ticket is a thin path through every layer it needs (schema, API, UI, tests). A ticket
  that finishes one layer delivers nothing a user can see and hides integration problems
  until the end.
- Each ticket can be demonstrated or verified on its own.
- Each fits in one fresh agent session.
- Each lists the tickets that must finish before it starts. List only real blockers;
  extra edges remove the chance to work in parallel.

**Wide mechanical changes** (renaming a column, retyping a shared symbol) cannot be
sliced vertically, since one edit breaks every caller. Sequence them as expand, migrate,
contract: add the new form beside the old; move callers over in batches, one ticket per
batch, each blocked by the expand; delete the old form in a final ticket blocked by every
batch. The build stays green throughout because the old form still exists.

## Ticket body

```markdown
## What to build
The behaviour this ticket makes work, end to end, from the user's side.

## Acceptance criteria
- [ ] ...

## Blocked by
References, or "None". Omit when native blocking links carry this.
```

Leave out file paths and code for the same reason as in a spec: they go stale.
