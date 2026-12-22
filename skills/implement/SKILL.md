---
name: implement
description: Build the work described by a ticket, a set of tickets or a whole spec, test-first, then review and commit it. Use when the user says "implement this ticket", "build the spec" or "work through these issues".
disable-model-invocation: true
---

# Implement

**Tracker.** Follow what the repo's `CLAUDE.md` or `AGENTS.md` says. Otherwise use GitHub
issues through `gh` when the remote is GitHub, and files under `.scratch/<feature>/` when
it is not.

## One ticket

1. Fetch the ticket and its spec. State the ticket's title before starting; ask when the
   reference is ambiguous.
2. Build it with `tdd` at the seams the spec agreed, following the language skill for
   the code itself.
3. Run the type check and the touched tests as you go, and the full suite once at the
   end. Running the whole suite on every cycle slows the loop.
4. Commit to the current branch.
5. Run `spec-review` over the commits from this session and commit the fixes on top.

## A whole spec, in parallel

Use this when the tickets carry blocking links and you would sooner orchestrate than
drive each one. The tickets form a graph. At any moment some are ready: every ticket
whose blockers are done.

1. Read the spec and all tickets. Create one integration branch.
2. Start a fresh sub-agent per ready ticket, each in its own git worktree branched from
   the integration branch, in the background. Each follows "One ticket" steps 1 to 4 and
   merges the integration branch tip into its own branch before reporting done.
3. As each finishes, merge its branch into the integration branch, then start whatever
   tickets that unblocked.
4. Keep hands-on work, debugging included, in sub-agents. Brief them with pointers to
   the spec, ticket and commits; pasted copies spend context and drift from the source.
5. When every ticket is merged, run `spec-review` on the integration branch and fix the
   findings in one fresh sub-agent.
6. Close the tickets the way the tracker closes work, remove the worktrees, and report
   the branch. Open a pull request only when the user asks, written with `pr`.
