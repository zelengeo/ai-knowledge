---
title: Display an independent test result next to agent completion
type: tool
status: inbox
evidence: T1
sources:
  - https://github.com/sshah03/recalc
tags:
  - testing
  - verification
  - claude-code
applies_to:
  - recalc
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

Recalc can pair a coding session with a test cell that reruns after changes.

## When to use

Several agents are producing changes and you need to check which are ready.

## Procedure

1. Associate each session with the correct checkout and a named acceptance test.
2. Verify that changing the code invalidates the previous result. Exercise a known failure.
3. Check that the test result belongs to the latest code before accepting completion.

## Evidence

The project documents reactive test cells and an optional Claude Code completion gate. This is a tool capability, with no measured defect reduction.

## Open questions

Can a stale green result survive a branch switch?
