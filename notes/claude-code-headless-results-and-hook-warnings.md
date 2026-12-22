---
title: Inspect earlier answers and hook failures in headless Claude Code
type: tool
status: inbox
evidence: T1
sources:
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.353
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.348
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.346
tags:
  - claude-code
  - automation
  - hooks
  - observability
applies_to:
  - claude-code@2.1.353
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

A headless Claude Code run can have multiple answers and may continue after a managed hook fails.

## When to use

The final answer is missing an earlier result or a scheduled run depends on a hook.

## Procedure

1. For JSON output, preserve earlier_results when background work triggers another turn. Compare all answers with the expected checks.
2. Check for evidence that required hooks completed. On Windows, absence of the terminal warning in captured JSON proves nothing.
3. If using OpenTelemetry, count failed spans and inspect error.type separately from application test failures.

## Evidence

2.1.346 added error metadata and changed failed span status. 2.1.348 added managed-hook stderr warnings, limited on Windows to terminal text output. 2.1.353 added earlier_results.

## Open questions

Which independent signal confirms the mandatory review hook ran?
