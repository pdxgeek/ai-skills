---
name: pr
description: The shape of a pull request description - a visual summary, before-and-after evidence, and a merge-risk call. Use whenever writing or rewriting a PR or merge request body.
---

# Pull request body

A reviewer should see what changed, that it works, and how risky the merge is, without
reading prose. Skip preamble and use the project's `GLOSSARY.md` terms.

```markdown
## Summary
<the smallest visual that shows the change>

## Evidence
**Before:** <screenshot, output or failing test>
**After:** <screenshot, output or passing test>

## Merge risk
**Reversible:** <yes or no, and why>
**Blast radius:** <what could be affected>
```

## Summary

Choose the form that fits the change. One is usually enough.

| The change is about | Show |
|---|---|
| Logic or an algorithm | Pseudocode |
| Runtime control flow | An indented call tree |
| UI structure | A component tree with the state that matters |
| File responsibilities, a broad refactor | A shallow file tree with a comment per entry |
| Interaction between parts | A Mermaid sequence or flow diagram |

When the surrounding shape already exists, show the same form as a `diff` block so the
added and removed lines stand out. Show the whole block when most of it is new. Keep
only the calls, files and states needed to make the point, with a short line of text
beside each visual.

## Evidence

Show before and after. A screenshot is best for a visual change. Otherwise show an
execution: the test that failed and now passes, or the command output. A claim with no
run behind it is not evidence; when something could not be verified, say so here.

## Merge risk

Say whether the change can be rolled back cheaply. Destructive migrations, deleted data
and published contracts cannot, and deserve a slower review. Name what the change could
affect beyond its own files: consumers of an API, layout on other screen sizes, jobs
reading the same table.
