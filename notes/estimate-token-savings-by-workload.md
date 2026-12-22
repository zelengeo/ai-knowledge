---
title: Split read-only and editing sessions in token cost estimates
type: tool
status: inbox
evidence: T1
sources:
  - https://github.com/localixai/tokendoctor
tags:
  - claude-code
  - context
  - cost
applies_to:
  - tokendoctor
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

TokenDoctor estimates the impact of configuration changes by replaying previous sessions.

## When to use

Considering a change intended to reduce coding costs.

## Procedure

1. Separate read-only work from editing sessions and record comparable successful outcomes.
2. Compare estimates by group. Confirm a candidate on a fresh task before applying it widely.

## Evidence

The upstream plugin page reports savings on a coding day alongside higher cost for read-only work. It gives insufficient experimental detail to forecast savings here.

## Open questions

How closely do replay estimates match fresh sessions?
