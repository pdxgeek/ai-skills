---
name: domain-modeling
description: Build and sharpen a project's domain language and decision record. Use when a term is fuzzy or overloaded, when the user and the code disagree about how something works, when writing or editing GLOSSARY.md, or when recording an architecture decision (ADR).
---

# Domain modeling

Keep one shared language for the project and write it down the moment it settles. This
skill is for changing the model. Reading `GLOSSARY.md` for vocabulary is a habit every
task should have and needs no skill.

## Where things live

- `GLOSSARY.md` at the repo root holds the terms.
- `docs/adr/NNNN-short-title.md` holds the decisions, numbered in order.
- A repo with several bounded contexts has a root `GLOSSARY-MAP.md` that points to one
  `GLOSSARY.md` and one `docs/adr/` per context. Follow the map; do not create one
  unless the user asks.
- Create a file only when there is something to put in it. Empty scaffolding goes stale.
- Ask before creating `GLOSSARY.md` or the first ADR in a repo that has none, since that
  starts a convention the team has to keep. Update existing ones without asking.

## During the conversation

- **Challenge conflicts.** When the user's word disagrees with the glossary, stop and
  ask which meaning stands. Two meanings for one word end up as two behaviours in code.
- **Sharpen vague words.** Offer a precise term when one word is doing several jobs
  ("account": the customer or the login?).
- **Test with scenarios.** Invent a concrete edge case and ask what happens. Relationships
  that sound clear in the abstract often break on the first example.
- **Check the code.** When the user states how something works, read the code. Report a
  contradiction and ask which side is right.
- **Write it down at once.** Update `GLOSSARY.md` when a term is resolved. Batched updates
  get forgotten.

## Glossary entries

```markdown
## Order
A customer's request to buy one or more items, from submission until fulfilment or
cancellation.
_Not:_ purchase, basket.
```

One term, one or two sentences, and the words to avoid. No implementation detail: no
table names, classes or file paths. Those change and the glossary should not.

## ADRs

Offer an ADR only when all three hold, because a record of every small choice buries the
ones that matter:

1. Reversing the decision later would be expensive.
2. A future reader would be surprised by it without the context.
3. Real alternatives existed and one was chosen for stated reasons.

```markdown
# 0007 Event-sourced orders

Status: accepted (2026-03-02)

## Context
What forced the decision.

## Decision
What was chosen.

## Alternatives
What was rejected, one line each, with the reason.

## Consequences
What gets easier and what gets harder.
```

When a decision changes, write a new ADR and mark the old one `superseded by NNNN`.
The history is the point of the record.
