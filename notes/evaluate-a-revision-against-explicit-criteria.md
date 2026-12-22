---
title: Give the evaluator a fixed criterion for each revision
type: technique
status: inbox
evidence: T3
sources:
  - https://www.aihero.dev/how-to-improve-your-llm-powered-app
tags:
  - evals
  - agents
  - feedback
applies_to: []
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

A separate evaluator can return criterion-specific feedback for a second generation pass.

## When to use

An answer needs qualitative improvement after deterministic checks pass.

## Procedure

1. Write down the criterion and an acceptable example before the first attempt.
2. Ask an evaluator to identify a specific mismatch. Give the generator only the actionable feedback and the original requirement.
3. Limit iterations and compare the final output to the original with a human reviewer.

## Evidence

AI Hero describes an evaluator and generator loop. The guide provides no controlled comparison against a single pass. The iteration cap is a proposed local safeguard.

## Open questions

Does a second pass fix the original issue without introducing a different failure?
