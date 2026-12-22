---
title: Record Copilot Fusion effort when comparing agent runs
type: tool
status: inbox
evidence: T1
sources:
  - https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/
tags:
  - copilot
  - routing
  - evals
applies_to:
  - copilot-fusion
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

Copilot Fusion can choose a different workflow and model mix on each turn within an effort level.

## When to use

Comparing a routed agent with a fixed model.

## Procedure

1. Record the client, effort level, task and permitted tools.
2. Compare cost per successful task and elapsed time over repeated runs. Keep Standard, High and Max results separate.

## Evidence

GitHub describes per-turn routing and distinct allowed plans by effort level. Its cited Coding Agent Index result concerns Fusion Max in Copilot CLI. It cannot be applied to all levels.

## Open questions

Which tasks benefit from changing the effort setting?
