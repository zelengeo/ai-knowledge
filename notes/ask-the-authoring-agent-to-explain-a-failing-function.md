---
title: Ask the authoring agent to explain a failing function before retrying
type: technique
status: inbox
evidence: T3
sources:
  - https://blog.remote-mcp.com/p/the-grug-brained-ai-developer-an-e3a
tags: [debugging, review, testing]
applies_to: []
added: 2026-12-26
last_verified: 2026-12-26
verified_by: agent
---

When generated code fails, ask its author to explain the choice, assumptions and boundary cases before requesting another patch. The explanation gives the reviewer a claim to test.

## When to use

A small change looks plausible but fails for a known input, and another rewrite would make the cause harder to isolate.

## Procedure

1. Keep the failing diff fixed. Give the authoring session the failing input and observed result.
2. Ask it to explain the chosen implementation, name the assumptions behind it and trace the boundary cases it considered. Request an explanation only.
3. Pick one assumption and check it against the contract or a failing test. For a threshold bug, compare the value at the threshold with the values immediately below and above it.
4. Request a narrow fix once the mismatch is clear. Rerun the failing case and its neighbours.

## Evidence

[Josh Warwick's debugging section](https://blog.remote-mcp.com/p/the-grug-brained-ai-developer-an-e3a) reports that asking the authoring model these three questions sometimes exposed a mistake. The account gives no example trace, model version or success rate. The boundary test above is a proposed local check.

## Open questions

How often does the explanation identify a failing case that a fresh reviewer misses?
