---
title: Show branch and context use together in Claude Code
type: technique
status: inbox
evidence: T2
sources:
  - https://www.aihero.dev/creating-the-perfect-claude-code-status-line
tags:
  - aihero
  - claude-code
  - context
  - git
applies_to:
  - claude-code
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

A terminal status line can expose a wrong branch or a nearly full context window before another work item starts.

## When to use

Switching among several terminal sessions or worktrees.

## Procedure

1. Choose the repository name, branch, staged and unstaged counts and context percentage as the visible fields.
2. Compare the display to Git status in each worktree.
3. At a task boundary, use the display to decide whether to save a handoff and start fresh.

## Evidence

Pocock shows a working ccstatusline layout and the fields he selected. No threshold for loss of accuracy was tested.

## Open questions

Is the worktree path needed to distinguish two checkouts of the same repository?
