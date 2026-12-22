---
title: End a short implementation plan with open decisions
type: technique
status: inbox
evidence: T2
sources:
  - https://www.aihero.dev/my-agents-md-file-for-building-plans-you-actually-read
tags:
  - aihero
  - agents-md
  - planning
applies_to: []
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

Matt Pocock separates unanswered questions from the steps in a short plan so the human can settle them before execution.

## When to use

A plan is long enough to skim past an assumption that changes scope.

## Procedure

1. Request one short plan for the next slice with a final list of unresolved questions.
2. Answer the scope questions and name an observable success check.
3. Implement that slice, run the check and review the diff before starting another cycle.

## Evidence

The author publishes the two planning constraints he uses and describes his plan, execution, test and commit cycle. Any effect on review time is unmeasured.

## Open questions

Which unanswered question would most change the cost of the next slice?
