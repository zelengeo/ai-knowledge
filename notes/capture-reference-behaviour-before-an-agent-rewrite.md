---
title: Capture reference behaviour before an agent rewrite
type: technique
status: inbox
evidence: T2
sources:
  - https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/
tags:
  - testing
  - differential-testing
  - agents
applies_to: []
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

A working binary can supply example inputs and expected outputs before an agent replaces its implementation.

## When to use

Preserving compatibility across a rewrite of a tool you can test.

## Procedure

1. Choose representative inputs and edge cases for the existing tool.
2. Capture stable outputs and exit states. Check for accidental behaviours that should be excluded.
3. Run the replacement on the same fixtures and review differences one at a time.

## Evidence

Armin Ronacher describes generating tests against a readline binary and using them during a reimplementation. No coverage figure or equivalence proof was supplied.

## Open questions

Which platform-specific differences belong in separate fixtures?
