---
title: Separate reversible preparation from feature activation
type: technique
status: inbox
evidence: T2
sources:
  - https://www.aihero.dev/watch-me-ship-a-21-000-line-feature-with-mattpocock-skills~ez95n
tags:
  - aihero
  - review
  - stacked-pr
  - feature-flags
applies_to: []
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

A large agent change can be reviewed as a sequence of reversible PRs followed by a separate activation decision.

## When to use

Reviewing a working feature that mixes scaffolding, migration and a switch in production behaviour.

## Procedure

1. Ask for a dependency list and identify the first change with lasting effects on data or external systems.
2. Propose a stack in which each earlier PR passes independently and can be reverted. Exercise the old path while the new path stays disabled.
3. Review activation separately. Check rollback on a representative fixture before exposing the new path.

## Evidence

Matt Pocock describes requesting this split during review of a 21,000-line course tooling change. The production flag was a rehearsal. The article gives no production rollback measurements.

## Open questions

Which part of the diff would still have effects after a Git revert?
