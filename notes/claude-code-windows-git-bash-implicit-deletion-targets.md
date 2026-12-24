---
title: Check the target of Windows Git Bash cleanup in Claude Code auto mode
type: tool
status: inbox
evidence: T1
sources:
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.358
tags: [claude-code, windows, permissions]
applies_to: [claude-code@2.1.358]
added: 2026-12-24
last_verified: 2026-12-24
verified_by: agent
---

Claude Code 2.1.358 on Windows can evaluate a Git Bash removal whose target depends on a working directory change and wildcard expansion. An operator may no longer see the previous prompt or refusal.

## When to use

Review a proposed cleanup step before allowing an unattended build to run in auto mode.

## Procedure

1. Ask for a read-only list of the resolved working directory and matched paths. Check the result against the intended build directory.
2. Keep the cleanup pending if the directory change can fail, the list includes source files or the scope is uncertain.
3. Record the shell, Claude Code version and permission mode with the review.

## Evidence

[Anthropic’s release](https://github.com/anthropics/claude-code/releases/tag/v2.1.358) describes this specific Windows Git Bash case. It gives no guarantee that a command will be approved or blocked. The release makes no claim about PowerShell. No cleanup was run.

## Open questions

Which build scripts depend on a human seeing a prompt before cleanup?
