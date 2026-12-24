---
title: Record the llm-anthropic version when comparing Claude 5.6 runs
type: tool
status: inbox
evidence: T1
sources:
  - https://github.com/simonw/llm-anthropic/releases/tag/0.32
  - https://simonwillison.net/2026/Dec/22/llm-anthropic/
tags: [llm, claude, models, evals]
applies_to: [llm-anthropic@0.32]
added: 2026-12-24
last_verified: 2026-12-24
verified_by: agent
---

Version 0.32 of llm-anthropic adds the model identifiers `claude-opus-5.6` and `claude-sonnet-5.6` to the LLM CLI provider.

## When to use

A CLI comparison cannot resolve a model that another coding client offers.

## Procedure

1. Record the client, installed provider version and exact model identifier in the run log.
2. Check the provider’s model list before diagnosing an account or API failure. Keep model discovery and completed requests as separate observations.

## Evidence

The [plugin release](https://github.com/simonw/llm-anthropic/releases/tag/0.32) names both IDs. This establishes provider support only. No account access or inference was tested.

## Open questions

Does the evaluation record which provider resolved each model name?
