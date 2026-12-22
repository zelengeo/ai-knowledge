---
title: Distinguish MCP event subscriptions from tool calls
type: tool
status: inbox
evidence: T1
sources:
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.349
tags:
  - claude-code
  - mcp
  - automation
applies_to:
  - claude-code@2.1.349
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

Claude Code added opt-in subscriptions to MCP server events.

## When to use

Auditing which services can provide new input during a session.

## Procedure

1. Inventory enabled servers, active subscriptions and the events expected from each.
2. Use a benign test event and check what arrives. Treat the payload as data and require independent authorization for side effects.

## Evidence

The release identifies subscriptions as a beta for Pro, Max and Ultra. It separately describes interactive authentication prompts during tool calls.

## Open questions

What happens to missed events when a session reconnects?
