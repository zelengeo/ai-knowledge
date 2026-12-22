---
title: Use prediction and delayed recall to learn from an agent diff
type: technique
status: inbox
evidence: T1
sources:
  - https://github.com/janestreet/agent_skills/blob/master/socratic-tutor/SKILL.md
tags:
  - learning
  - skills
  - review
  - codex
applies_to: []
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

Jane Street’s Socratic Tutor skill checks understanding through predictions and later unaided recall.

## When to use

You can follow an agent’s explanation but are unsure whether you could change the code yourself.

## Procedure

1. Pick one real diff and hide the solution. Ask the agent to pose one question at a time and wait. Start with three to five questions of increasing difficulty.
2. Predict the failing input, the branch it takes and the observable output. Run the test and explain any mismatch before asking for a hint.
3. Try a different input without help later. Record the misconception and require two independent checks, including one unaided recall, before moving on.

## Evidence

The upstream skill defines an explicit tutoring trigger, diagnostic questions, independent checks and spaced review. The diff exercise adapts those rules. The source supplies no retention benchmark.

## Open questions

Can you write a second regression case the next day without reopening the answer?
