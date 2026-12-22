---
title: Check shared ChatGPT and Codex usage before a long run
type: tool
status: inbox
evidence: T1
sources:
  - https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits
  - https://help.openai.com/en/articles/6825453-chatgpt-release-notes
tags:
  - codex
  - chatgpt
  - usage
  - scheduling
applies_to:
  - codex
  - chatgpt
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

On Plus, Pro and Business, advanced ChatGPT work and Codex draw from a shared allowance.

## When to use

A scheduled task and interactive coding share a subscription, or a run stops at a usage limit.

## Procedure

1. Open Settings > Usage and check the remaining allowance and reset times before starting a large batch.
2. Use Instant text chat for lightweight questions when it meets the need. Reserve enough capacity for the next coding task.
3. If a job stops early, check the last completed item and resume from recorded state after reset.

## Evidence

OpenAI’s December release notes announce the change. The help article names the plans, describes token-based usage and exempts Instant text chat, subject to abuse safeguards. Remaining percentage cannot predict a fixed number of runs.

## Open questions

How much of a typical day’s allowance does the two-day watchlist consume?
