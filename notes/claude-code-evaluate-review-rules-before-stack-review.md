---
title: Evaluate REVIEW.md on old PRs before reviewing a branch stack
type: tool
status: inbox
evidence: T1
sources:
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.352
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.347
tags:
  - claude-code
  - review
  - evals
applies_to:
  - claude-code@2.1.352
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

Claude Code can test review rules on earlier PRs and group findings by branch in a stack.

## When to use

A new review instruction might flag every dependent branch or repeat old false positives.

## Procedure

1. Select merged changes with known defects and some clean controls. Use /eval-builder on an eligible paid plan to compare REVIEW.md revisions.
2. Count known catches and irrelevant findings separately. Keep the examples fixed.
3. Use /code-review --stack and inspect the grouping locally. Publishing comments is a separate decision.

## Evidence

2.1.347 introduces the evaluation beta. 2.1.352 documents stack review and routing of optional comments to the PR that owns the finding.

## Open questions

Does the review identify the introducing branch when a later commit exposes a defect?
