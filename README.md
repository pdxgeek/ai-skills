# ai-skills

Skills for AI coding agents, packaged for Claude Code. Two kinds live here: coding
standards, one per language, and workflow skills that cover the work around the code.

## Coding standards

Each skill teaches one language the same way: modern features used for what they are for, immutable data, small
named functions, one home for every rule, errors that travel to one handler, structured
logs, and tests that run the real thing with fakes passed in.

| Skill | Covers |
|---|---|
| `skills/java-coding` | Java 17/21/25 with Spring Boot: records, sealed types, Optional, streams, JPA, transactions, SLF4J, JUnit 5, AssertJ, Testcontainers, jolta for JDKs |
| `skills/typescript-coding` | TypeScript on Node: strict types, discriminated unions, zod at the boundary, Hono/Fastify/Express layering, server-rendered TSX, pino, Vitest, MSW |
| `skills/python-coding` | Python 3.12/3.13/3.14: frozen dataclasses, pydantic at the boundary, FastAPI, SQLAlchemy 2.0 on Postgres, structlog, pytest, uv and ruff |
| `skills/rust-coding` | Rust on stable (edition 2024) with tokio: newtypes, enums for state, typed errors, traits for wiring, clippy, tests with fakes |
| `skills/other-coding-languages-guidelines` | Every other language (Go, Kotlin, C#, SQL, shell, Terraform and the rest): the same standard with the language-specific parts removed, in one file with no references |

## Workflow skills

One short `SKILL.md` each, no references. They name each other where one hands off to
the next, so install the ones a skill mentions alongside it.

| Skill | Use it to |
|---|---|
| `skills/grilling` | Be interviewed about a plan until nothing is assumed |
| `skills/domain-modeling` | Keep `GLOSSARY.md` and ADRs sharp |
| `skills/codebase-design` | Shape deep modules and place seams |
| `skills/research` | Gather cited facts from primary sources |
| `skills/prototype` | Answer one design question with throwaway code |
| `skills/to-spec` | Write the conversation up as a spec |
| `skills/to-tickets` | Split a spec into vertical-slice tickets |
| `skills/implement` | Build a ticket or a whole spec, test-first |
| `skills/tdd` | Run the red-green loop at agreed seams |
| `skills/diagnosing-bugs` | Find a hard bug from a failing signal |
| `skills/spec-review` | Review a diff against standards and against its spec |
| `skills/pr` | Write a pull request body |
| `skills/handoff` | Pass work to a fresh session |
| `skills/retro` | Improve the agent's environment after a session |
| `skills/writing-for-agents` | Write skills and steering files |

The usual path: `grilling`, then `to-spec`, `to-tickets`, `implement` (which runs `tdd`
and `spec-review`), `pr`, and `retro`. The tracker is whatever the repo's `CLAUDE.md`
says; failing that, GitHub issues through `gh`, or files under `.scratch/`.

## Layout of a coding skill

Every coding skill has the same shape so an agent loads only what the task needs:

```
skills/<name>/
  SKILL.md                    # the standard in brief; loaded whenever the skill triggers
  references/style.md         # types, data, functions, errors, async
  references/architecture.md  # layout, wiring, config, database, HTTP, logging, tooling
  references/testing.md       # what to fake, what to run for real, test shape
  references/stack.md         # preferred libraries, databases, queues, AWS services; and what not to use (not yet in rust-coding)
  references/refactoring.md   # the sub-skill for changing code that already works
```

`SKILL.md` is under 200 lines and carries a table saying which reference to open for which
kind of task. The references hold the depth, the version notes and the worked examples.
Keep it that way: new rules go in the reference that owns the topic, and `SKILL.md` gets
one line pointing at it only when the rule matters on every task.

## Installing

For every project on a machine, copy or symlink into the user skills folder:

```bash
ln -s "$PWD/skills/python-coding" ~/.claude/skills/python-coding
```

For one repository, copy the folder into `.claude/skills/` and commit it, so every agent
working on that repo gets the same standard:

```bash
cp -R skills/python-coding /path/to/repo/.claude/skills/
```

A repository copy wins over this repo when they drift; sync it back here when a rule
changes.

## The preferred stack

`references/stack.md` in each skill is the list of default picks, keyed by need: Postgres
for relational data, SQS for queues, SNS for fan-out, Caffeine for a Java in-process
cache, and so on. Each pick is proven: widely deployed, maintained by an organisation,
stable API, long release history. The repo's existing choice wins where it differs, and a
library not on the list needs a one-line reason in the pull request.

The list will grow. To add a pick:

- Add one row to the table that owns the need, with the reason in the Notes column. A
  pick with no reason gets argued with.
- When the pick is replacing something, add a row to **Not this** saying what and why.
- The **Platform** table is shared across all three skills and stays identical. Change it
  in every `stack.md` in the same commit.
- Keep `SKILL.md` untouched; it already points at `stack.md`.

## Writing a new skill

Follow `skills/writing-for-agents`. For a coding skill, also mirror the references above;
a language with no async story can leave the section out.

## Credits

The workflow skills are adapted from Matt Pocock's
[skills](https://github.com/mattpocock/skills) (MIT), rewritten and condensed to this
repo's conventions. See `THIRD_PARTY.md`.

`other-coding-languages-guidelines` takes its working habits (state assumptions, keep it
simple, change only what was asked, verify against a goal) from
[andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) (MIT).
