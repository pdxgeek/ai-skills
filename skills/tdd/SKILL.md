---
name: tdd
description: Test-first development in red-green cycles. Use when the user asks for TDD, red-green-refactor, a failing test first, or wants a feature or bug fix built one tested slice at a time.
---

# Test-driven development

One failing test, the least code that passes it, repeat. This skill covers the loop.
What makes a good test, what to fake and what to run for real are in the language skill's
`references/testing.md` (`java-coding`, `typescript-coding`, `python-coding`,
`rust-coding`); read it before writing the first test.

## Agree the seams first

A seam is the public interface a test goes through. When the spec or ticket already
names the seams, use those and do not ask again; a sub-agent has nobody to ask.
Otherwise, before any test, list the seams you plan to test, with one line each on what
a test there catches and what it misses, and confirm the list with the user. Testing effort is finite; agreeing the seams puts it on
the paths that matter. Prefer an existing seam and the highest one that reaches the
behaviour. When the shape of the interface is itself in doubt, read `codebase-design`.

Name tests in the project's domain language (`GLOSSARY.md` when present).

## The loop

1. **Red.** Write one test for one behaviour and watch it fail for the expected reason.
   A test never seen failing may be unable to fail.
2. **Green.** Write only enough code to pass. Code for tests not yet written is a guess
   about requirements.
3. **Repeat.** Let what the last cycle taught you pick the next test.

Refactoring happens after the behaviour is complete and green, as its own step. Mixing it
into the loop makes a red test ambiguous: new behaviour or broken refactor.

## Failure modes

- **All tests first, then all code.** Tests written in bulk describe imagined behaviour
  and lock in a structure before anything is known. Go one slice at a time.
- **Coupled to implementation.** The test mocks internal collaborators or checks through
  a side channel, so it breaks on refactor while behaviour is unchanged.
- **Tautological.** The expected value is computed the way the code computes it. Take
  expected values from an independent source: a literal, a worked example, the spec.
- **Fake drift.** A fake returns what the real dependency never would. Base it on a
  recorded response, the dependency's types, or a contract test.
