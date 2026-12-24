---
title: Check Claude Code retention by workspace and model
type: tool
status: inbox
evidence: T1
sources:
  - https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models
tags: [claude-code, privacy, models]
applies_to: [claude-code, claude-opus-5.6]
added: 2026-12-24
last_verified: 2026-12-24
verified_by: agent
---

Anthropic’s covered-model policy distinguishes the workspace, access route and model. The change leaves consumer plans under their existing retention terms.

## When to use

A team with a zero data retention requirement is considering Opus 5.6 for repository work.

## Procedure

1. Identify the selected model and whether Claude Code uses an Anthropic workspace, Enterprise sign-in or a cloud provider.
2. Check the organization’s approved configuration for that workspace or cloud account and region. Confirm any exception with its owner before sending project content.
3. If eligibility is unclear, keep the existing approved route and leave retention settings unchanged.

## Evidence

[Anthropic’s policy](https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models) describes a 30-day default for covered inputs and outputs, with exceptions. Eligible enterprises can retain legacy zero data retention for Opus 5.6 for internal use or products where end users cannot prompt Claude. Bedrock and Google Cloud require activation on the account or project. Enterprise Frontier Safeguards has separate terms. No workspace was inspected.

## Open questions

Does the project record the approved route alongside the model ID?
