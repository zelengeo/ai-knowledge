---
title: Separate upstream skill requirements from linter policy
type: tool
status: inbox
evidence: T1
sources:
  - https://github.com/skillland-io/skill-validator
tags:
  - skills
  - lint
  - review
applies_to:
  - skill-validator
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

Skill Validator distinguishes quoted guidance from thresholds its maintainers selected.

## When to use

Deciding whether a SKILL.md finding should block a pull request.

## Procedure

1. Inspect the cited source and the rule’s ourCall field.
2. Check the surrounding folder for broken links, duplicate skill names and unexpected scripts.
3. Decide which checks are mandatory locally. Verify invocation on representative tasks separately.

## Evidence

The maintainer documents source quotations, project-defined thresholds, folder checks and GitHub annotations. A passing lint result gives no evidence that a skill triggers correctly.

## Open questions

Which findings actually predict a failed invocation?
