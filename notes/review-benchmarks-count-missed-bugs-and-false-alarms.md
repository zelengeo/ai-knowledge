---
title: Measure missed bugs alongside review precision
type: comparison
status: inbox
evidence: T2
sources:
  - https://kodus.io/en/amazon-ergo-vs-claude/
tags:
  - review
  - evals
  - benchmarks
applies_to:
  - amazon-ergo@1.0
  - claude-opus@5.5
  - claude-sonnet@5.5
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

In one review benchmark all three single reviewers found fewer than one third of the reference bugs despite precision above 75%.

## When to use

Choosing an automated reviewer or deciding how much a clean report means.

## Procedure

1. Freeze a set of merged diffs and an independently checked defect list.
2. Run each reviewer with the same context. Count detected defects, misses, false positives and cost per detected defect.
3. Inspect unmatched comments for legitimate bugs absent from the reference set.

## Evidence

Kodus used 30 PRs from five projects and 236 reference bugs. Ergo, Opus and Sonnet found 75, 73 and 66 in Balanced mode. Precision was 82.4%, 75.3% and 83.5%. Opus 5.5 judged matches, a potential source of bias.

## Open questions

Would the ordering persist with human matching on this project’s PRs?
