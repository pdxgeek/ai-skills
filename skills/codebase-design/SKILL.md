---
name: codebase-design
description: Vocabulary and tests for designing deep modules. Use when designing or reshaping a module's interface, deciding where a seam belongs, making code easier to test, judging whether an abstraction earns its place, or surveying a codebase for modules worth deepening.
---

# Codebase design

Aim for deep modules: a lot of behaviour behind a small interface. Callers learn little
and get much; maintainers fix a thing in one place. The language skills
(`java-coding`, `typescript-coding`, `python-coding`, `rust-coding`) say how to write the
code inside a module. This skill is about the module's shape.

## Vocabulary

Use these words consistently. Loose synonyms ("component", "service", "boundary") hide
which idea is meant.

| Term | Meaning |
|---|---|
| Module | Anything with an interface and an implementation: a function, a class, a package, a slice across tiers. |
| Interface | Everything a caller must know to use the module correctly: the signature, plus invariants, ordering, error modes, config and performance. |
| Depth | Behaviour reachable per unit of interface learned. Deep is much behind little; shallow is an interface nearly as complex as its body. |
| Seam | A place where behaviour can be swapped without editing that place. It is where the interface lives. |
| Adapter | A concrete thing that fills a seam: the Postgres repository, the in-memory fake. |
| Leverage | What callers gain from depth: one implementation serves many call sites and tests. |
| Locality | What maintainers gain from depth: change, bugs and knowledge collect in one place. |

## Tests to apply

- **Deletion test.** Imagine the module gone. If the complexity disappears, it was a
  pass-through. If it reappears in every caller, the module was earning its place.
- **The interface is the test surface.** Tests cross the same seam callers do. Wanting to
  test past the interface means the module is the wrong shape.
- **Two adapters make a seam real.** With one adapter the seam is a guess. Add a seam only
  when something varies across it; a production implementation and a test fake count.
- **Depth belongs to the interface.** A deep module may be built from small swappable
  parts inside. They stay private and off the interface.

## Shaping an interface

- Cut methods, then parameters, then ask what else can move inside. Each one removed is
  something no caller has to learn.
- Take dependencies as arguments. A module that builds its own collaborators cannot be
  tested without them.
- Return results in preference to mutating arguments. A returned value can be asserted
  on; a side effect has to be hunted for.

## Deepening an existing cluster

Sort what the cluster depends on, because each kind is handled differently:

| Dependency | Treatment |
|---|---|
| Pure logic in the same process | Pull it inside the module. No seam needed. |
| Local stateful resource (database, filesystem) | Seam with a real adapter in tests, running in a container or temp dir. |
| Remote system you own | Seam with a fake that honours the same contract. |
| Third party | Seam with a fake at the network edge; take its behaviour from recorded responses or the provider's docs. |

Replace the old shallow tests with tests through the new interface. Keeping both layers
means every refactor breaks tests that prove nothing new.

## Design it twice

When the interface is the open question, draft two or three clearly different shapes
before picking. Sub-agents with fresh context work well, one per constraint ("fewest
methods", "most flexible", "optimised for the common caller"). Compare on depth, locality
and where the seam falls, then choose or combine.

## Surveying a codebase

Start with the areas that change most (`git log` shows them), since deepening pays back
through future changes. Look for concepts that need many small files to understand,
modules that fail the deletion test, and code that is hard to test through its current
interface. Report candidates with the files involved, the friction, and the proposed
shape. Do not re-open a decision an ADR already settled unless the friction is real, and
say so when you do.
