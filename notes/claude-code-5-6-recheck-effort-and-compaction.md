---
title: Check effort and compaction when moving to Claude 5.6
type: tool
status: inbox
evidence: T1
sources:
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.354
tags:
  - claude-code
  - context
  - models
applies_to:
  - claude-code@2.1.354
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

Claude Code moves saved 5.5 account selections to 5.6 on eligible plans, but saved effort and auto-compaction choices do not carry over.

## When to use

A previously repeatable task changes cost or behaviour after a model switch.

## Procedure

1. Check the active model and whether settings explicitly pin a model ID.
2. Check /effort and /autocompact before repeating a baseline run. Record their values with the result.

## Evidence

The release says explicit settings IDs remain in place, Enterprise rollout needs admin enablement and the new Opus and Sonnet models start at medium effort.

## Open questions

Which existing model comparisons depend on a saved account preference?
