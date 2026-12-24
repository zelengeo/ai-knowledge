---
title: Check the screenshot returned by Dardo over MCP
type: tool
status: inbox
evidence: T1
sources:
  - https://github.com/manurueda/dardo/blob/main/SECURITY.md
  - https://github.com/manurueda/dardo
tags: [mcp, claude-code, privacy, computer-use]
applies_to: [dardo]
added: 2026-12-24
last_verified: 2026-12-24
verified_by: agent
---

Dardo can return a screenshot to an MCP client after an action. A voice command transcribed locally can still lead to screen content entering a remote model conversation.

## When to use

Evaluating a Mac desktop bridge for a coding agent that checks a UI.

## Procedure

1. Map the speech recognizer, desktop tool and calling client separately. Identify the recipient of each image and where the client stores its conversation.
2. Scope the test to one disposable app window with synthetic data. Review visible labels and custom text fields before sharing it.
3. Check what the client receives after a harmless navigation request. Treat approval for a later write as a separate decision.

## Evidence

The [project’s security notes](https://github.com/manurueda/dardo/blob/main/SECURITY.md) describe the image returned to other programs, Claude Code conversation storage and the limits of masking custom password fields. The [README](https://github.com/manurueda/dardo) describes its MCP interface and local speech recognition. These are documented behaviours. No software was installed or run.

## Open questions

Does the intended client retain images after its visible session ends?
