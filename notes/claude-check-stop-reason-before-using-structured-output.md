---
title: Check schema enforcement before consuming a successful HTTP response
type: tool
status: inbox
evidence: T1
sources:
  - https://platform.claude.com/docs/en/build-with-claude/structured-outputs/output-that-never-matches
tags:
  - claude-api
  - tools
  - structured-output
applies_to:
  - claude-api
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

A Claude API response can return HTTP 200 with stop_reason set to schema_enforcement_failed.

## When to use

A worker relies on strict JSON or strict tool input.

## Procedure

1. Inspect the final stop reason before parsing the result or dispatching a client tool.
2. On this stop reason discard the response and exclude it from history. Check for server-side effects before a bounded retry.
3. If it repeats, compare required fields with the prompt and the available input. Route an unrepresentable case for review.

## Evidence

Anthropic documents a streaming equivalent in message_delta, no automatic SDK retry for this stop reason and a deliberately unsatisfiable test schema for models after Claude 5.5.

## Open questions

Can a replay duplicate an external effect after a server tool already ran?
