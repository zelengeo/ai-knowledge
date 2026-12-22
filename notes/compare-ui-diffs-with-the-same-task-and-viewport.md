---
title: Compare agent UI proposals using the same record and viewport
type: technique
status: inbox
evidence: T2
sources:
  - https://no-slop-ui.dev/
tags:
  - skills
  - ui
  - review
applies_to: []
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

A concrete lookup task can expose information lost in an agent’s layout change.

## When to use

An interface looks cleaner but users still have to find and inspect a particular record.

## Procedure

1. Keep the data, viewport and target record fixed. Compare how many relevant rows are visible and how many actions reach the target.
2. Repeat on a phone and check whether filters, ownership and details remain accessible.

## Evidence

The No Slop UI example compares eight releases at 1280 by 800. Cards show three complete entries while the target is fifth. The table shows all eight. This example measures visible records only.

## Open questions

Does the compact version preserve readable text and keyboard focus?
