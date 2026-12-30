---
title: Chorus stages gated writes separately from the evidence in a change request
type: tool
status: inbox
evidence: T1
sources:
  - https://buildwithchorus.com/docs
  - https://buildwithchorus.com/security
  - https://buildwithchorus.com/review
tags: [codex, mcp, code-review, verification]
applies_to: [chorus]
added: 2026-12-30
last_verified: 2026-12-30
verified_by: agent
---

Chorus documents two different review decisions. The preview shows what the proposed change does. The action plan lists the external calls that Merge will run after approval.

## When to use

An agent has prepared a change spanning several pull requests, a feature flag and an issue tracker. A working preview answers only part of the approval question.

## Procedure

1. Ask for one observable claim per change and the artifact that tests it. For a price change, compare the amount already paid with the amount due in a before-and-after view. Use a trace for a sequence of clicks.
2. Separately list every staged write in order, including its target, exact arguments, precondition and expected result. Identify reads that have already happened.
3. Compare the plan with the scope you authorized. For a preview-only request, flag a staged rollout even if all UI checks pass.
4. For a failed step, ask which earlier effects remain and how to verify them before retrying.

## Evidence

The [Chorus docs](https://buildwithchorus.com/docs) distinguish immediate connector reads from writes held for Merge. The vendor's controls page describes gated tools waiting for human approval. Its review example places a 10% rollout after three PR merges and before an issue update, with checks around the rollout. These are documented semantics and a worked example. The example provides no timing comparison, independent enforcement test or guarantee that prior actions roll back.

## Open questions

- Which connector operations are gated in the deployment under review?
- Which changes to the plan invalidate an existing approval?
