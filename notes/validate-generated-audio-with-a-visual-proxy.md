---
title: Inspect a visual proxy when an agent cannot hear generated audio
type: technique
status: inbox
evidence: T2
sources:
  - https://simonwillison.net/2026/Dec/21/claude-5-6/
tags:
  - verification
  - multimodal
  - claude
applies_to:
  - claude-opus@5.6
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

In one session Opus 5.6 rendered generated audio as an image to estimate levels when it could not listen directly.

## When to use

A coding agent produces a media artifact in a format its current tools cannot inspect.

## Procedure

1. Identify a measurable property such as clipping or a long silent interval.
2. Inspect a waveform or numeric summary and record what the proxy actually tests.
3. Have a person listen before accepting claims about quality.

## Evidence

Willison reports observing the image conversion while testing media generation. The example demonstrates a workaround and contains no accuracy comparison with listening.

## Open questions

Which audible defects would still pass a level check?
