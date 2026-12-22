---
title: Separate sandbox creation from network approval in Datasette Agent
type: tool
status: inbox
evidence: T1
sources:
  - https://github.com/datasette/datasette-agent-sandbox-sprites
  - https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/
tags:
  - sandbox
  - network
  - tools
applies_to:
  - datasette-agent-sandbox-sprites
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

The Sprites backend for Datasette Agent separates guest creation from requests for internet access.

## When to use

Evaluating a workflow that downloads an input and then processes it offline.

## Procedure

1. Identify which step creates a billable guest and who can delete it.
2. Scope network access to the required host for acquisition, then disable it before processing.
3. Check the active policy and clean up the guest after the task.

## Evidence

The plugin README distinguishes information queries, first use, host-specific requests and unrestricted access. The author’s demo identifies this as the first backend for the sandbox abstraction.

## Open questions

What state remains accessible to later sessions?
