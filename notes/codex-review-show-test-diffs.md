---
title: Keep test changes visible in Codex pull request review
type: technique
status: inbox
evidence: T1
sources:
  - https://developers.openai.com/codex/changelog/
tags:
  - codex
  - review
  - testing
applies_to:
  - codex-app@26.1209
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

Codex can expand test diffs by default, so a reviewer can check the acceptance test alongside the implementation.

## When to use

An agent changed both the code and the tests that are meant to catch a regression.

## Procedure

1. In Settings > Code Review or the pull request diff options, turn off Collapse test files by default.
2. Read the changed assertion first. Predict which input would fail on the base commit and why.
3. Ask for the result of that case against the old and new implementations. Check whether a weakened assertion, fixture or mock could explain the green run.

## Evidence

The December 10 Codex app entry documents the setting and both places to change it. The review exercise is a proposed use of that setting.

## Open questions

Which recent fix still passes its new test when the implementation change is removed?
