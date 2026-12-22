---
name: research
description: Investigate a question against primary sources and save the findings as a cited Markdown file. Use when the user wants a topic researched, wants API or documentation facts gathered before a decision, or asks for findings to be written up with sources.
---

# Research

Size the question first. When one source will answer it (a single doc page, one file of
source), read it inline and answer with the citation; write no file unless asked. A
sub-agent costs more than the lookup.

When it needs several sources or a comparison, hand the reading to a background
sub-agent with a fresh context, so the main thread keeps working and stays free of page
dumps. Brief it to:

1. **Use primary sources**: official documentation, source code, specifications, the
   provider's own API reference. A blog post about the docs is a lead to follow back to
   the source, and is not itself evidence.
2. **Cite every claim** with a link to the source that owns it, and only links it opened
   in this session. Mark anything it could not confirm as unconfirmed.
3. **Write one Markdown file**: the question, the short answer, then the findings with
   their citations, then open questions.
4. **Save it where the repo keeps such notes.** With no existing convention, use
   `docs/research/<topic>.md` and report the path.

Check the installed version of a library before trusting documentation for it; docs
describe the latest release, which may not be the one in the lockfile.
