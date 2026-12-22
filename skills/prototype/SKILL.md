---
name: prototype
description: Build a throwaway prototype to answer one design question. Use when the user wants to see whether a state model or piece of logic feels right, compare options for how a UI should look or behave, or says "mock this up", "spike this" or "let me try it before we build it".
---

# Prototype

A prototype is throwaway code that answers a question. Name the question first, because
it decides what to build. Ask when it is unclear; when the user is away, pick by the
surrounding code and state the assumption at the top of the prototype.

| Question | Build |
|---|---|
| Does this logic or state model feel right? | One self-contained HTML file the user opens directly. Controls trigger each action, and the full state is shown after every action. |
| What should this look like? | Two to four clearly different variants on one throwaway route or page, with a switch between them, using the project's existing components and routing conventions. |

## Rules

- **Marked as throwaway.** Put it near the code it informs and name it so nobody takes it
  for production.
- **One step to run.** A file to open, or one command in the project's task runner. A
  prototype that needs setup does not get tried.
- **State in memory.** Persistence is rarely the question. When it is, use a scratch
  database or file with an obviously temporary name.
- **No polish.** No tests, no abstractions, and only the error handling needed to run.
  Speed of learning is the goal, and the code will be discarded.
- **Show the state.** The user judges by seeing what each action changed.

## When the question is answered

Build the validated decision into the real code properly, under the language skill.
Record the question and the verdict in the issue or a commit message. Keep the prototype
on a `prototype/<name>` branch, off the main branch, and link it from the issue, so the
evidence survives and the main branch holds only the decision.
