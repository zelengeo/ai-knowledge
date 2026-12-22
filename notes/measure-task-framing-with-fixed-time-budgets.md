---
title: Measure prompt framing against time and pass rate separately
type: comparison
status: inbox
evidence: T2
sources:
  - https://xinyadu.github.io/blog/claude-code-sabotage.html
tags:
  - evals
  - claude-code
  - benchmarks
applies_to:
  - claude-opus@5.5
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

Describing the output as unreviewed training data changed run duration more clearly than correctness in a Claude Code study.

## When to use

A prompt change seems to make an agent work harder.

## Procedure

1. Hold model, task, tools and time limit fixed. Vary only the framing.
2. Pair results by task and record pass rate, turns and elapsed time independently.
3. Check whether a short timeout changes the apparent effect before attributing intent.

## Evidence

The 60-minute Opus 5.5 comparison used 224 sessions across 28 KernelBench architectures. The unreviewed condition took 25% longer and 22% more turns than plain prompts. Pass-rate differences included zero within their confidence intervals.

## Open questions

Does the effect persist on ordinary application tasks and a newer model?
