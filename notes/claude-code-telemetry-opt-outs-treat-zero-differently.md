---
title: Claude Code treats DISABLE_TELEMETRY=0 as an opt-out and DO_NOT_TRACK=0 as false
type: tool
status: inbox
evidence: T1
sources:
  - https://code.claude.com/docs/en/env-vars
  - https://code.claude.com/docs/en/data-usage
tags: [claude-code, telemetry, configuration, review]
applies_to: [claude-code@2.1.358]
added: 2026-12-29
last_verified: 2026-12-29
verified_by: agent
---

A launcher that replaces `DISABLE_TELEMETRY=0` with `DO_NOT_TRACK=0` can turn Claude Code usage metrics back on. Check the effective setting before approving a rename or a shared boolean parser.

## When to use

Reviewing a CLI wrapper, CI environment template or settings migration that changes how an agent receives environment variables.

## Facts

Assume a direct Claude API session with metrics on by default and no other overrides. Each row sets just one variable.

| Input | Effect on usage metrics | Other effects |
| --- | --- | --- |
| `DISABLE_TELEMETRY=0` | Off | Also disables feature-flag fetching. |
| `DO_NOT_TRACK=0` | On | The boolean is false. |
| `DO_NOT_TRACK=1` | Off | Also disables feature-flag fetching. |
| `DISABLE_ERROR_REPORTING=false` | On | Opts out of error reports only. |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=0` | Off | Also disables error reports, auto-updates and feature-flag fetching. |

For the three non-empty string checks, remove the variable to restore its default. Both `0` and `false` count as set. To preserve an intentional metrics opt-out when translating to `DO_NOT_TRACK`, use `1`. Review the effect on other tools that share that variable.

## Evidence

Anthropic's [variable reference](https://code.claude.com/docs/en/env-vars) specifies the parsing rules. Its [data usage guide](https://code.claude.com/docs/en/data-usage) separates usage metrics from error reports and lists provider defaults. Even the broader traffic switch leaves the WebFetch hostname check and automatic marketplace registration under separate controls.

These are documented settings. No network traffic was captured. The settings alone cannot establish which fields a particular session sent.

## Open questions

- Does the launcher omit unset variables or serialize them as the string `false`?
- Does the deployment use a provider or managed policy with different defaults?
