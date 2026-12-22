---
title: Identify subscription-backed LLM runs by provider
type: tool
status: inbox
evidence: T1
sources:
  - https://github.com/simonw/llm-openai-via-codex
  - https://simonwillison.net/2026/Dec/18/llm-openai-via-codex/
tags:
  - codex
  - llm
  - usage
applies_to:
  - llm-openai-via-codex@0.1a1
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

The llm-openai-via-codex plugin uses an authenticated Codex CLI session to access models from an existing subscription.

## When to use

Comparing model runs from different command line clients.

## Procedure

1. Record the provider prefix, model and reasoning effort alongside each result.
2. Account for this work when budgeting [shared usage](codex-and-chatgpt-share-a-usage-allowance.md).

## Evidence

The plugin repository identifies the authentication dependency and effort option. Willison’s release entry describes a compatibility fix and the subscription billing path. No plugin was installed.

## Open questions

Can the run log distinguish subscription usage from a separate API provider?
