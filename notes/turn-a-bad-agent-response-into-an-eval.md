---
title: Turn one rejected response into a repeatable eval
type: technique
status: inbox
evidence: T3
sources:
  - https://www.aihero.dev/what-are-evals
tags:
  - aihero
  - evals
  - testing
applies_to: []
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

A rejected response supplies a concrete input for testing the next prompt or model.

## When to use

A user can explain why an answer failed but the current test suite accepts it.

## Procedure

1. Redact the original input and record the behaviour that would have satisfied the user.
2. Choose a deterministic assertion where possible. Write down what a human must judge for the rest.
3. Run the current and proposed systems on the same examples and inspect regressions alongside the original failure.

## Evidence

The AI Hero guide illustrates a misinterpreted UI request and outlines inputs, task and scorers. Its example is illustrative and provides no measured gain.

## Open questions

Would two reviewers agree on the success condition for the hard case?
