---
title: Audit Codex CLI runs with the JSON event stream
type: tool
status: inbox
evidence: T1
sources:
  - https://github.com/openai/codex/releases/tag/rust-v0.178.0
  - https://github.com/openai/codex/releases/tag/rust-v0.179.0
tags:
  - codex
  - cli
  - observability
  - automation
applies_to:
  - codex-cli@0.178.0
  - codex-cli@0.179.0
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

Codex CLI 0.178.0 expanded the events reported by codex exec --json and distinguished warnings from errors.

## When to use

A job reports success and you need to establish whether a required check actually ran.

## Procedure

1. Capture the event stream for a small local task with a known test. Keep it private because tool inputs may contain sensitive data.
2. Match the expected command to its result and exit status. Separate warnings from errors and record missing evidence as unknown.
3. Compare the event record with the test runner output. Verify the saved model and effort when resuming an old job.

## Evidence

The 0.178.0 release lists previously omitted tool calls, hook prompts and subagent activity. Resume and fork preserve the saved model, provider and reasoning effort unless overridden. The 0.179.0 release adds separate approval for an unsandboxed retry. These are CLI claims.

## Open questions

Does the project wrapper preserve both the event stream and the final process exit code?
