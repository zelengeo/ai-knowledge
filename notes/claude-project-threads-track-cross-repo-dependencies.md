---
title: Review merge order across Claude project threads
type: tool
status: inbox
evidence: T1
sources:
  - https://claude.com/resources/articles/projects-redesigned
tags:
  - claude-code
  - multi-repo
  - review
applies_to:
  - claude-code
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

Claude Code projects can delegate a cross-repository task to parallel threads and assemble their results.

## When to use

Several clients depend on a shared API migration.

## Procedure

1. Define the compatibility window and name the participating repositories.
2. Request a separate diff and test result per repository, followed by an explicit merge order.
3. Check callers against both interface versions before removing the old path.

## Evidence

Anthropic’s project beta illustrates a thread per repository, client tests and a proposed PR order. Compatibility checking is a suggested review step.

## Open questions

Which thread owns the final test across repositories?
