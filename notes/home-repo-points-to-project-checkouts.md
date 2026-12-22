---
title: Use a home repo to plan across separate checkouts
type: technique
status: inbox
evidence: T2
sources:
  - https://www.aihero.dev/the-home-repo-pattern
tags:
  - aihero
  - context
  - agents-md
  - multi-repo
applies_to: []
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

A home repo gives an agent a starting point for shared vocabulary and links to the checkouts that own a cross-repo change.

## When to use

A feature spans a service and a client maintained in different repositories.

## Procedure

1. List each repository, its responsibility, local path, remote and visibility. Keep private details out of public indexes.
2. Place shared terminology and planning instructions in the home repo. Keep build and test commands with each project.
3. Start planning from the index. Check each local AGENTS.md and identify the owner of every diff before editing.

## Evidence

Pocock describes the directory layout, inventory and path pointers. This is a practitioner pattern with no measured speedup.

## Open questions

Which pointer would break on a second Windows machine?
