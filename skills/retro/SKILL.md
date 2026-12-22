---
name: retro
description: Look back over a coding session and propose improvements to the agent's environment - docs, checks, standards and tooling. Use when the user asks for a retrospective, or asks "what would have made that easier" or "how do we stop that happening again".
disable-model-invocation: true
---

# Retro

Propose changes to the environment the agent works in. The code itself is out of scope.
Read `writing-for-agents` first, since most fixes are edits to documents agents read.
Review the session the user names, from its logs when needed; default to this one.

## What to look for

| Category | The sign | The fix |
|---|---|---|
| Navigation | The agent took long to find a file or fact | A one-line pointer in `CLAUDE.md` or `AGENTS.md` to where it lives |
| Automated checks | A mistake a machine could have caught | Wire up the lint, type check or test that would catch it. Read the repo's scripts and CI first: a check that exists but never runs is the finding |
| Coding standards | Review missed a mistake | A mechanical pattern becomes a lint rule or hook. A judgement call becomes a rule in the language skill's reference, with its reason |
| Steering files | `CLAUDE.md` or `AGENTS.md` is large | Move rules out to standards or checks, and delete lines that change nothing |
| Tool cost | An expensive or noisy tool call | A narrower command, a script, or a quieter output mode |
| Information access | A needed fact was unreachable | Log capture, read-only access to the service, a saved fixture |

Prefer a deterministic check to a written rule wherever one is possible. A check runs
every time; a rule depends on being read. A repo with no pre-commit hook and no CI job
for lint, types and tests is a finding in itself.

Standards are best enforced at review. The implementing agent is busy exploring and
debugging, while the reviewer gets a diff and has attention to spare.

## Report

List the candidates most severe first. For each: what happened in the session, the
proposed change, and where it goes. Make no change until the user picks.
