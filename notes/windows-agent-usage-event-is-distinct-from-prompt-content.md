---
title: Distinguish a Windows coding-agent usage event from prompt collection
type: technique
status: inbox
evidence: T2
sources:
  - https://xusheng.dev/posts/windows-coding-agent-telemetry/
tags:
  - windows
  - privacy
  - codex
  - telemetry
applies_to:
  - windows-11@26200.9974
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

A Windows 11 study observed a coding-agent usage bitmap in a diagnostic upload queue.

## When to use

Reviewing what a newly installed development machine reports.

## Procedure

1. Record the OS build and check Settings > Privacy & security > Diagnostics & feedback.
2. Distinguish optional diagnostic settings, local event generation and actual transmission when documenting findings.

## Evidence

Xusheng Li inspected an ARM64 VM with an enabled experiment and found a queued event with optional diagnostics on. The inspected report contained no prompt text or source code. This observation does not establish the settings or event content on this PC.

## Open questions

Which builds and policies enable the event?
