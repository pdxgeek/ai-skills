---
name: other-coding-languages-guidelines
description: How to write code in any language that has no dedicated skill here - Go, Kotlin, C#, Ruby, PHP, Swift, C, C++, SQL, shell, Terraform, CI pipelines and the rest. Use it every time you write, change, review or test code in a language other than Java, TypeScript, Python or Rust, even when the user only says "add a function", "fix this bug" or "clean this up". For those four languages use java-coding, typescript-coding, python-coding or rust-coding instead.
---

# Writing code in other languages

The same standard the language skills teach, with the language-specific parts removed.
It applies to a new module and to a two-line fix alike. For a trivial change, apply the
scope and verification rules and skip the rest.

## How to work

**Before writing.** Read the surrounding file and one neighbour to learn the
conventions: naming, layout, how dependencies arrive, how errors are reported, which
logger and test tools are in use. The repo's convention wins over this document, because
consistency inside a codebase is worth more than any single rule. Check the installed
version of the language and of any library before using an API; agents assume a newer
version than the lockfile has.

**When the request is unclear.** Say what you are assuming. When two readings would
lead to different code, lay both out and ask. A silent guess gets built on and is
expensive to unwind.

**Set the finish line first.** Turn the task into something that can be checked: a
failing test that should pass, a command whose output should change. For several steps,
write a short plan with the check for each. A goal that can be verified lets you loop
without the user; "make it work" does not.

**Before calling it done.** Run the project's formatter, linter, build and the tests
covering what you touched. Report what was verified and how. When something could not be
verified, say that first.

## Scope of a change

- Every changed line traces to the request. Unrelated edits make the diff harder to
  review and are where surprise regressions come from.
- Leave neighbouring code, comments and formatting as they are, even where you would
  have written them differently. Mention a problem you notice; fix it only when asked.
- Clean up what your own change orphaned: imports, variables and functions it left
  unused. Dead code that was already there stays unless the user wants it gone.

## Simplicity

- Build what was asked and nothing beside it. An unrequested option or feature has to be
  tested, documented and maintained by someone who did not want it.
- No abstraction for a single use. Wait for the second caller, when the right shape is
  visible.
- Handle the failures that can happen. Guards for states the types or callers rule out
  hide the real invariants.
- When the draft is several times longer than the problem seems to need, stop and
  rewrite it. Length is usually a sign the approach is wrong.

## The standard in brief

- **Types.** Use the strictest mode the language offers. Model states so an invalid one
  cannot be built, in whatever form the language has: sum types, sealed classes, enums.
- **Data.** Immutable by default; return new values in preference to mutating arguments.
  Shared mutable state is the hardest kind of bug to trace.
- **Functions.** Small, named for their effect, one level of abstraction each. An
  orchestrator calls the steps in turn and each step returns to it.
- **One home per rule.** A business rule, a constant or a query lives in one place, so a
  change is one edit.
- **Boundaries.** Parse and validate input where it enters (HTTP, files, env, queue
  messages) and trust it inside. Read configuration once at startup, so a missing value
  fails the boot and not a request.
- **Dependencies.** Pass them in as parameters. Code that builds its own collaborators
  cannot be tested without them. Prefer the standard library, then what the repo already
  uses; a new dependency needs a one-line reason.
- **Errors.** Let them travel to the one layer that can act on them, with the original
  cause attached. Never swallow one, and never show a stack trace or query to a client.
- **Logging.** Structured, through the project's logger: a constant message naming the
  event, values as fields. Log each event once. No secrets.
- **Tests.** Test behaviour through the public interface. Pass in small fakes for the
  project's own code and run real infrastructure, such as a database, in a container.
  Mock only the network edge. See `tdd` for the loop.
- **Comments** say why, never what.

## Reporting

State what changed and what was verified, in plain sentences. When you went against this
standard because the repo does it differently, say so in one line. An observable change
in behaviour is the headline.
