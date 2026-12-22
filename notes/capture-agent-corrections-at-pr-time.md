---
title: Ask what went wrong before the agent hands off the PR
type: technique
status: inbox
evidence: T2
sources:
  - https://deepsense.ai/blog/harness-engineering-for-coding-agents-9-patterns-for-more-reliable-ai-assisted-development/
tags:
  - agents-md
  - review
  - hooks
  - feedback
applies_to: []
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

A team got an empty incident log from standing instructions and recovered concrete examples by asking at the end of the task.

## When to use

The same correction keeps coming up in new sessions.

## Procedure

1. Before the PR, ask what the agent tried, what failed, what you corrected and what finally worked. Allow an explicit answer of none.
2. Check each example against a diff, test failure or review comment. Save just the reproducible cases.
3. Group repeat failures and put the check where it can catch the next one. See [enforcement choices](pstack-correct-fixes-repeated-agent-mistakes-at-highest-enforcement-level.md).

## Evidence

The deepsense.ai team reports that both AGENTS.md and a skill failed to elicit ongoing records. A direct retrospective recovered incidents from memory. A stop hook was proposed, with no measured improvement reported.

## Open questions

How many of the recalled incidents can a reviewer independently confirm?
