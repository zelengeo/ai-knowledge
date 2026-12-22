---
title: Review saved corrections as inputs to the next run
type: tool
status: inbox
evidence: T1
sources:
  - https://github.com/Parcha-ai/agentrun/blob/main/README.md
tags:
  - agents
  - memory
  - context
applies_to:
  - agentrun
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

AgentRun can carry an owner’s corrections into later runs as a whole file.

## When to use

An agent keeps applying a shortcut that was appropriate to only one task.

## Procedure

1. Inspect the stored corrections for task-specific assumptions.
2. Scope each reusable rule and remove sensitive or expired material from future context through the supported review interface.
3. Replay a case where the old advice should apply and one where it should not.

## Evidence

The AgentRun README describes a correction from a grade or follow-up entering corrections.md and the whole file being included under Learned. It distinguishes observation from enabling learning.

## Open questions

How does the harness handle mutually inconsistent corrections?
