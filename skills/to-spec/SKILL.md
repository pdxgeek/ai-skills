---
name: to-spec
description: Turn the current conversation into a written spec and publish it to the issue tracker. Use when the user says "write this up as a spec", "turn this into a PRD" or "make an issue for what we just agreed".
disable-model-invocation: true
---

# To spec

Write down what the conversation already decided. Do not interview the user; use
`grilling` first when decisions are still open.

**Tracker.** Follow what the repo's `CLAUDE.md` or `AGENTS.md` says. Otherwise use GitHub
issues through `gh` when the remote is GitHub, and a file at `.scratch/<feature>/spec.md`
when it is not.

## Steps

1. Read enough of the codebase to describe the current state. Use `GLOSSARY.md` terms
   and respect ADRs in the area.
2. List the seams the feature will be tested through. Prefer existing seams and the
   highest one that reaches the behaviour; fewer seams means fewer places tests can break.
   Confirm the list with the user.
3. Write the spec with the sections below and show the draft to the user.
4. Publish once they approve. An issue notifies people and is awkward to take back.

## Sections

| Section | Content |
|---|---|
| Problem | What is wrong today, from the user's side. |
| Solution | What they will be able to do, from the user's side. |
| User stories | A numbered list, "As a <role>, I want <capability>, so that <benefit>". Cover every case discussed, including the unhappy paths. |
| Implementation decisions | Modules to add or change, interface changes, schema and API contracts, and the choices made with their reasons. |
| Testing decisions | The agreed seams, what gets tested, and existing tests to use as a model. |
| Out of scope | What was raised and deliberately left out. |

Leave out file paths and code. They go stale before the work is finished. The exception
is a snippet from a prototype that states a decision more exactly than prose can (a
schema, a state machine, a type): include the decisive part and say where it came from.
