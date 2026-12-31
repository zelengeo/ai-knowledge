---
title: Check generated code provenance before reviewing a GNU package patch
type: technique
status: inbox
evidence: T1
sources:
  - https://www.gnu.org/philosophy/tentative-no-llm-code.html
tags: [code-review, coding-agents, provenance, gnu]
applies_to: [gnu-packages]
added: 2026-12-31
last_verified: 2026-12-31
verified_by: agent
---

GNU's interim guidance asks maintainers to hold new LLM-generated code pending an FSF conclusion. It treats code already included in a package separately.

## When to use

Before assigning implementation to a coding agent or recommending acceptance of a GNU package change. Check the current project guidance first.

## Procedure

1. Identify the target package and whether the patch contains generated code. Record unknown provenance as a question for the contributor.
2. For new generated code, flag the interim request for the maintainer before spending time on a detailed review. Passing tests do not resolve provenance.
3. For existing generated code, check whether the maintainer has a private generation record including prompts. Flag new dependencies that would make removal harder. The notice requests no immediate purge.

## Evidence

The [GNU notice](https://www.gnu.org/philosophy/tentative-no-llm-code.html) was first posted on 21 May 2026. Its December feed appearance does not establish a new decision. It addresses GNU packages and leaves the underlying copyright questions open.

## Open questions

How does the individual package handle a human-written patch that received only an agent review?
