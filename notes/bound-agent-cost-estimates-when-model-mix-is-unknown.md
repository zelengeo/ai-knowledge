---
title: Bound an agent cost estimate when the model mix is unknown
type: technique
status: inbox
evidence: T1
sources:
  - https://www.irif.fr/~scherer/ai/position-paper/tasks.ml
  - https://www.irif.fr/~scherer/ai/position-paper/ai-position-paper.pdf
tags: [evals, cost, codex, caching]
applies_to: []
added: 2026-12-24
last_verified: 2026-12-24
verified_by: agent
---

An aggregate token count can support a range of cost estimates when the model split is missing. The range depends on which models and token categories the estimate includes.

## When to use

A coding benchmark reports usage across several models without per-model totals.

## Procedure

1. Separate uncached input, cached input, output and cache writes. Mark unavailable counters as unknown.
2. For each candidate model, multiply each known count by its matching rate for the run date and sum. Record excluded charges.
3. Report the two endpoint scenarios and label any blended estimate with its assumed share. For a common mix across categories, interpolate between the endpoints.
4. Keep these estimates separate from a subscription bill. Ask for per-model counters if the choice changes across scenarios.

## Evidence

The [paper’s OCaml supplement](https://www.irif.fr/~scherer/ai/position-paper/tasks.ml) includes a CompCert optimization example with 2,810.60 million uncached input tokens, 27,288.33 million cached and 71.85 million output. It tests 0%, 20% and 100% Astra using two 6.2 models as proxies. Cache writes were unreported and counted as zero. These endpoints bound that simplified calculation only. The paper PDF yielded binary text in the reader, so this claim covers the supplement alone.

## Open questions

Can the run logger preserve per-model cache writes and reads before aggregating?
