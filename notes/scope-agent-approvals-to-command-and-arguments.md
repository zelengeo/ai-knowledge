---
title: Scope credentialed approvals to exact commands and arguments
type: technique
status: inbox
evidence: T2
sources:
  - https://blog.antonio.cx/running-agents-with-lend
tags:
  - permissions
  - sandbox
  - credentials
applies_to:
  - lend
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

A remote agent can request a narrowly approved operation while the credential remains on a separate machine.

## When to use

A sandbox needs a specific authenticated result.

## Procedure

1. Identify the smallest operation and the output the agent actually needs.
2. Require review of the destination and arguments. Put a short time or use limit on repeated approvals.
3. Check revocation on disconnect and inspect returned output for sensitive material.

## Evidence

The author describes using lend with an SSH proxy, local approvals and leases matching exact arguments. Leases end on screen lock or session exit. No independent audit is claimed.

## Open questions

Can a permitted command read unrelated data or return credential material?
