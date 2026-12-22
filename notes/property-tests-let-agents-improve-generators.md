---
title: Keep the property fixed while an agent improves the input generator
type: technique
status: inbox
evidence: T1
sources:
  - https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra/
tags:
  - testing
  - evals
  - property-based-testing
applies_to:
  - ephyra
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

Ephyra separates the property a person wants to enforce from the input generator an agent improves.

## When to use

Example tests pass but edge cases depend on combinations of input values.

## Procedure

1. Specify an independent invariant. For a sort, check order and preservation of duplicate counts.
2. Let the agent vary the generator using execution feedback. Review changes to the invariant separately.
3. Shrink any counterexample and retain a deterministic failing case before investigating the code.

## Evidence

Datadog reports 535 upstream reports across 26 systems with minimal reproducers. Maintainers confirmed 373 and fixed 313 at publication. The experiment used a conventional property-testing loop, so the counts do not establish an advantage over other libraries.

## Open questions

Which invariant could survive a completely different implementation?
