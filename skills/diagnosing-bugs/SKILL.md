---
name: diagnosing-bugs
description: A disciplined loop for hard bugs and performance regressions. Use when the user says "debug this" or "diagnose", or reports something broken, throwing, flaky, failing intermittently or slower than it was, and the cause is not obvious from a first read.
---

# Diagnosing bugs

Build a signal that shows the bug, shrink it, then reason from evidence. Redact secrets
from every command and output you show; read credentials from the environment so they
never appear in a script.

## 0. Size the bug

Spend a few minutes reading the error and the code it points at. When the cause is
plain and a test can confirm it, go straight to step 5. Use the full loop when the first
read does not explain the symptom, the failure is intermittent, or a first fix did not
hold.

## 1. Build a feedback loop

This step is most of the work. With one fast command that fails on this bug, the cause
can be found by search. Without it, reading code produces theories nobody can check.

Ways to get one, cheapest first:

- A failing test at whichever seam reaches the bug.
- A curl or CLI call with fixed input, compared against known-good output.
- A headless browser script asserting on the DOM, console or network.
- A replay of a captured request, payload or event log.
- A small harness that calls the suspect path directly.
- A property or fuzz run, when the output is only sometimes wrong.
- `git bisect run`, when a good and a bad commit are known.
- The same input through the old and new version, diffed.

Then tighten it: faster (skip unrelated setup), sharper (assert the exact symptom),
deterministic (pin time, seed randomness, isolate files and network). For a flaky bug
raise the failure rate with repetition, parallelism or stress until it fails often enough
to work against. Run repetition, stress and fuzz loops only against a local or disposable
environment; a shared one has other users and real data.

**Done when** one command exists, you have run it, and it fails on the user's exact
symptom, gives the same verdict each run, takes seconds, and needs no human. If you
cannot build one, stop, list what you tried, and ask for access to an environment that
reproduces it or for a captured artefact. Do not move on to theories.

## 2. Reproduce and minimise

Confirm the failure matches what the user described; a nearby failure leads to the wrong
fix. Then remove inputs, config, data and steps one at a time, re-running after each.
Stop when removing anything makes the loop pass. A small repro leaves fewer suspects and
becomes the regression test.

## 3. Hypothesise

Write three to five ranked hypotheses before testing any. A single hypothesis anchors
on the first plausible idea. Each states a prediction: "if X is the cause, changing Y
makes the failure disappear." One with no prediction cannot be tested, so sharpen or
drop it. Show the list to the user, who may know something that reorders it, and carry
on if they are away.

## 4. Instrument

- Each probe tests one prediction. Change one variable at a time, or the result cannot be
  attributed.
- Prefer a debugger or REPL; otherwise place logs at the points that separate the
  hypotheses. Logging everything buries the signal.
- Tag every temporary log with one unique prefix (`[DEBUG-a4f2]`) so cleanup is a single
  search.
- For performance, measure before changing anything: a timing harness, a profiler, a
  query plan. Then bisect.

## 5. Fix with a regression test

Turn the minimal repro into a failing test, watch it fail, apply the fix, watch it pass,
then re-run the original loop on the full scenario. Write the test only at a seam that
exercises the bug as it really occurs. When no such seam exists, say so: that is a design
finding (see `codebase-design`), and a test at a shallower seam would give false
confidence.

## 6. Clean up

- The original loop passes.
- The regression test passes, or the missing seam is reported.
- Every tagged debug log is gone.
- Throwaway harnesses are deleted.
- The commit message states the confirmed cause, so the next reader learns it.
