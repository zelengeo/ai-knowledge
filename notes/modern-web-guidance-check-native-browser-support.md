---
title: Check Baseline support before accepting a custom web component
type: technique
status: inbox
evidence: T1
sources:
  - https://github.com/GoogleChrome/modern-web-guidance
  - https://developer.chrome.com/blog/modern-web-guidance-v1?hl=en
tags:
  - skills
  - web
  - accessibility
  - evals
applies_to:
  - modern-web-guidance@1.0
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

Modern Web Guidance connects coding agents to browser compatibility information and native implementation patterns.

## When to use

An agent proposes a JavaScript dependency for a common browser interaction.

## Procedure

1. Ask for the native alternative and the exact browser target it requires.
2. Check Baseline support against project constraints. Test keyboard interaction and fallback behaviour.
3. Compare the two implementations with the same acceptance tests and record any missing behaviour.

## Evidence

Chrome describes its Baseline data and reports a Next.js team’s 180-run evaluation. Passes on its modern-web checks rose from 61% to 94% alongside an in-house design system. This measures a specific checklist.

## Open questions

Does the native implementation preserve behaviour for the oldest supported browser?
