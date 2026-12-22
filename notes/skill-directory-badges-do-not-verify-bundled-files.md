---
title: Check the files behind a skill directory listing
type: technique
status: inbox
evidence: T2
sources:
  - https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/
tags:
  - skills
  - windows
  - supply-chain
  - review
applies_to: []
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

JFrog found a Windows-targeting skill whose directory page showed three safe ratings while its bundled helper contained a malicious loader.

## When to use

Evaluating a third-party skill, especially after moving to a new machine.

## Procedure

1. Confirm the maintainer and exact revision through the upstream project.
2. Review the full file list and the purpose of bundled helpers as text. Stop on unexplained executables, hidden dependencies or instructions to run an installer.
3. Keep discovery and execution separate. Record the reviewed revision and repeat the check on updates.

## Evidence

JFrog examined helpers from 349 of 488 matching GitHub repositories and reported the loader in all 349. The other 139 were unavailable. Its December 21 example documents the mismatch with all three badges. These figures describe a selected campaign sample.

## Open questions

Can review show every bundled file that changed since the last accepted revision?
