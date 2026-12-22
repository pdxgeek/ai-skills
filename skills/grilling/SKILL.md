---
name: grilling
description: Interview the user about a plan, design or decision until nothing is left assumed. Use when the user says "grill me", asks to stress-test or poke holes in an idea, or wants a plan sharpened before any code is written. Inside a repository it also records the terms and decisions that get settled.
---

# Grilling

Question the user until both sides hold the same picture of the plan. Treat the plan as
a tree of decisions: each answer opens the decisions that depend on it.

## Size the session

Match the depth to the stakes. For a small or easily reversed decision, ask one round of
at most five questions and stop. Work the whole tree when the plan spans several
sessions of work or includes something hard to undo.

## Rounds

- Ask in rounds. A round holds every question that can be answered now, meaning nothing
  it depends on is still open. Batching saves the user from a drip of single questions.
- A question that depends on another question in the same round waits for the next
  round, because its wording will change once the first is answered.
- Number the questions. Give each a recommended answer, and phrase it so "yes" accepts
  the recommendation. The user can then clear a round in one line.
- After the answers arrive, work out what they unlocked and ask the next round.

## Facts and decisions

- Look facts up yourself: the filesystem, the code, the docs, the tools. Asking the user
  for something a search would find wastes their turn. Use a sub-agent for a lookup that
  would flood the context.
- Put every decision to the user and wait. A decision made silently is the assumption
  this skill exists to remove.

## In a repository

Also follow `domain-modeling`: challenge terms against `GLOSSARY.md`, and write settled
terms and hard-to-reverse decisions down as they land. Outside a repository, keep
nothing on disk.

## Done

The session ends when no open question remains and every fact has been checked. Summarise
the decisions and ask the user to confirm before acting on any of them.
