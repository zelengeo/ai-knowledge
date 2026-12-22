---
title: Bind agent review evidence to the exact commit
type: technique
status: inbox
evidence: T2
sources:
  - https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/
tags:
  - review
  - testing
  - verification
  - git
applies_to: []
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

A passing review covers the commit inspected. New pushes can invalidate its findings.

## When to use

A reviewer and a coding agent work on the same branch at the same time.

## Procedure

1. Record the reviewed commit and the tested acceptance condition.
2. Check a real end-to-end path. For a rewrite, compare outputs with the original on the same inputs.
3. Before relying on the result, compare the current head with the reviewed commit. Inspect subsequent changes and rerun affected checks.

## Evidence

The Claude Code team describes reviewing commits, exercising running applications and comparing implementations. The article explains how slow and flaky tests affect the feedback loop.

## Open questions

Which changes after the review require a full rerun?
