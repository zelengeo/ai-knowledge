---
title: Measure time waiting for review separately from code production
type: technique
status: inbox
evidence: T2
sources:
  - https://fion.ac/
  - https://complexdiscovery.com/harvard-researchers-find-ai-coding-agents-shifted-the-bottleneck-to-code-review/
tags:
  - review
  - metrics
  - workflow
applies_to: []
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

A multi-firm study found that more generated code coincided with longer review waits and smaller gains in finished work.

## When to use

An agent raises PR volume while the delivery queue grows.

## Procedure

1. Track first review latency, active review time, change requests and completed issues over comparable periods.
2. Compare similar changes and separate submission counts from deployments.
3. If waiting dominates, try a limit on simultaneous review requests and measure completion again.

## Evidence

Chen and Stratton’s working paper abstract describes 445 million events for 720,542 workers across 655 firms and variation in adoption timing. The authors report longer queues and more revisions. A local concurrency cap is a proposed experiment.

## Open questions

Do changes of comparable size wait longer after agent use increases?
