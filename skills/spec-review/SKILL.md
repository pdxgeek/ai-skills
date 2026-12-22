---
name: spec-review
description: Review a diff against its spec or ticket and against the repo's coding standards, reported as two separate axes. Use when the user asks whether an implementation matches its spec, issue or ticket, or asks for a spec review of a branch or PR. For a plain bug-hunting review with no spec in play, use the built-in code review.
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

## 4. Size the review

Run `git diff --merge-base <base> --shortstat` and pick the path:

| Diff | Path |
|---|---|
| Under about 200 changed lines in one language | Review inline, one axis then the other. Read only the language skill's `SKILL.md` |
| Larger, or several languages | Two sub-agents in parallel, each with a fresh context, so neither report colours the other. Add `references/refactoring.md` to the standards material |

Sub-agents cost a full context each, which a small diff does not repay.

## 5. Review on both axes

Give each reviewer the diff commands and the commit list.

- **Standards.** Give it the files from step 3. Ask for each breach with the rule cited
  (file and rule) and the hunk quoted, marked as a hard breach of a written rule or a
  judgement call.
- **Spec.** Give it the spec. Ask for requirements that are missing or partial, behaviour
  nobody asked for, and requirements implemented wrongly, each with the spec line quoted.

## 6. Report

Present the findings under `## Standards` and `## Spec`, unmerged and unranked across
axes. End with one line per axis: the count and the worst finding.
