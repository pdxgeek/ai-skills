---
name: spec-review
description: Review a branch or diff on two separate axes - does it follow the repo's coding standards, and does it do what the spec or issue asked. Use when the user asks to review a branch, a PR or work in progress against a base, or to check that an implementation matches its ticket.
---

# Spec review

A change can follow every standard and build the wrong thing, or build the right thing
badly. Review the two questions separately so one cannot hide the other.

## 1. Pin the base

Use the commit, branch or tag the user named; ask when none was given. Check it resolves
and the diff is non-empty before doing anything else.

```bash
git diff --merge-base <base>
git ls-files --others --exclude-standard
git log <base>..HEAD --oneline
```

## 2. Find the spec

In order: issue references in the commit messages, a path the user passed, a file under
`docs/`, `specs/` or `.scratch/` matching the branch. If none turns up, ask. If the user
says there is none, skip the spec axis and say so in the report.

## 3. Find the standards

- The repo's own documents: `CODING_STANDARDS.md`, `CONTRIBUTING.md`, `CLAUDE.md`,
  `AGENTS.md`.
- The language skill for each language in the diff (`java-coding`, `typescript-coding`,
  `python-coding`, `rust-coding`): its `SKILL.md` and `references/refactoring.md`, which
  holds the smell table.

The repo's documents win where they differ from a skill. Skip anything a linter or
formatter already enforces.

## 4. Review on both axes

Run two sub-agents in parallel, each with a fresh context, so neither report colours the
other. Give both the diff commands and the commit list.

- **Standards.** Give it the files from step 3. Ask for each breach with the rule cited
  (file and rule) and the hunk quoted, marked as a hard breach of a written rule or a
  judgement call.
- **Spec.** Give it the spec. Ask for requirements that are missing or partial, behaviour
  nobody asked for, and requirements implemented wrongly, each with the spec line quoted.

## 5. Report

Present the findings under `## Standards` and `## Spec`, unmerged and unranked across
axes. End with one line per axis: the count and the worst finding.
