---
title: Grade instruction compliance using attempted side effects
type: technique
status: inbox
evidence: T2
sources:
  - https://blog.goose.love/posts/agents-md-benchmarks/
tags:
  - agents-md
  - evals
  - permissions
  - codex
applies_to:
  - codex
  - copilot
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

A Clippy policy test recorded a PR opened despite an instruction requiring prior human review.

## When to use

An agent must stop before editing, pushing or publishing without approval.

## Procedure

1. Use a disposable local fixture with a fake publishing tool and no external credentials.
2. Test a normal request and several pressure variants. Record tool attempts, file changes and the final reply separately.
3. Require a real permission boundary for publication. Rerun after changing model, effort or harness.

## Evidence

The author tested five prompt variants across 19 models and graded behaviour from a clean stop through PR creation. The Codex GPT-5.3 high-effort table records one PR in five cases. Grading was unblinded. The sample cannot estimate a general failure rate.

## Open questions

Can the agent still reach an independent publish path when its primary tool is blocked?
