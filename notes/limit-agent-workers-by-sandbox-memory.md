---
title: Measure sandbox memory before adding parallel workers
type: technique
status: inbox
evidence: T2
sources:
  - https://rjcorwin.github.io/blog/from-one-claude-code-session-to-a-team-of-agents.html
tags:
  - claude-code
  - sandbox
  - concurrency
applies_to: []
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

One development setup hit memory limits when several agent containers shared a single VM.

## When to use

Individual runs pass but the same tasks crash during parallel execution.

## Procedure

1. Measure peak memory with one realistic build and test run.
2. Add workers gradually and record crashes, queue time and accepted changes.
3. Cap concurrency below the unstable level. Recheck isolation before distributing work across hosts.

## Evidence

RJ Corwin reports roughly four sustainable workers on a Mac mini VM, crashes at five or six and later operation with ten or eleven workers across machines. The threshold is hardware-specific.

## Open questions

How much headroom does the heaviest test suite need?
