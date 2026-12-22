---
name: handoff
description: Write a handoff document so a fresh agent or a colleague can continue the current work. Use when the user says "hand this off", "write a handoff" or "summarise this for the next session".
argument-hint: "What will the next session work on?"
disable-model-invocation: true
---

# Handoff

Write a Markdown document a reader with no access to this conversation can act on. Save
it to the OS temp directory (`$TMPDIR`, else `/tmp`) and report the full path; a handoff
in the workspace gets committed by accident.

- **Date it.** Open with the date and time and a line saying every claim was true then.
  Tell the reader to check branches, PRs and issues before relying on them.
- **Aim it.** When the user passed an argument, treat it as the next session's goal and
  shape the document around that.
- **State the position.** The goal, what is done, what is in progress, what is next, and
  anything tried and ruled out with the reason, so it is not tried again.
- **Point, do not copy.** Specs, ADRs, issues, commits and diffs are referenced by path
  or URL. A copy goes stale and the original does not.
- **Name the skills** the next agent should load.
- **Redact** keys, passwords and personal data.
