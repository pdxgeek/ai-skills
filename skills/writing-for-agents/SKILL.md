---
name: writing-for-agents
description: How to write documents an agent reads - skills, CLAUDE.md, AGENTS.md and the docs they point to. Use when creating or editing a skill in this repo or any other, trimming a steering file, or working out why an agent ignores or misapplies an instruction.
---

# Writing for agents

The goal is a document that makes the agent follow the same process every run, at the
lowest cost in context.

## Descriptions and pointers

A skill's `description`, or a line in `CLAUDE.md` naming a doc, sits in context on every
turn and decides whether the material behind it gets read.

- Say what the material is, then the situations that should trigger it.
- Lead with the action ("writing", "reviewing"), then the everyday phrasings a user
  would type ("add a function", "fix this bug"), then concrete signs in a diff.
- One trigger per distinct situation. Synonyms for the same situation cost tokens and
  add nothing.
- When an agent skips needed material, fix the pointer's wording before moving the
  material inline.

## What goes where

| Tier | Holds | Cost |
|---|---|---|
| `CLAUDE.md` / `AGENTS.md` | Pointers and the few rules that apply to every task | Paid every turn |
| `SKILL.md` body | The steps, and the rules every use of the skill needs | Paid when the skill triggers |
| `references/*.md` | Depth, version notes, worked examples | Paid only when the task reaches them |

- Keep `SKILL.md` under 200 lines, with a table saying which reference to open for which
  kind of task. A long file thins attention across all of it.
- Inline what every path through the skill needs. Move what only some paths need behind
  a pointer.
- Keep a concept's definition, rules and caveats under one heading, so reading one part
  brings the rest.

## Steps

- End each step on a condition the agent can check ("every modified model is listed"). A
  vague finish line ("understanding reached") gets crossed early.
- Make the condition demanding when thorough work matters: "every", "each", "none left".
- When later steps tempt the agent to rush an earlier one, split the document so they
  are out of view, across a real boundary such as a sub-agent or a new session.

## Wording

- Every rule carries its reason in one sentence. A rule without one gets argued with,
  and the reason lets the agent handle the case the rule did not foresee.
- State the behaviour you want. A prohibition names the unwanted behaviour and makes it
  more available. Keep "never" for hard guardrails, and pair it with what to do instead.
- Reuse one precise word for a recurring idea, preferably one the model already knows
  ("seam", "tracer bullet"). A coined term has to be defined before it helps.
- Say which version introduced an API. Agents assume the wrong installed version when
  the document does not tell them to check.
- Plain prose. No em-dashes, no "not X but Y", no bullet that is a paragraph.

## Pruning

- **One home per fact.** A rule stated twice drifts apart and costs double.
- **Do not restate the environment.** Scripts in the manifest, config files and `--help`
  are found by looking and cannot go stale. Write down what looking will not reveal: the
  unwritten convention, the reason for a choice, the trap.
- **Delete no-ops.** For each sentence ask whether the agent would behave differently
  without it. When the answer is no, remove the whole sentence. Settle disagreements by
  running the document, since the test is about the model's default behaviour.
- **Remove stale lines.** Adding feels safe and removing feels risky, so documents
  silt up. Prune on every edit.
