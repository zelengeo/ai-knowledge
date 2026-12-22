---
title: Check extracted PDF text against the rendered page
type: technique
status: inbox
evidence: T2
sources:
  - https://tomclancy.info/joshua-judges-ruth.html
tags:
  - verification
  - untrusted-content
  - pdf
applies_to: []
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

A PDF extractor can hand an agent values that a person cannot see on the page.

## When to use

An agent reads reports or attachments and relies on extracted numbers.

## Procedure

1. Build a harmless fixture with one visible value and a different invisible one. Compare the rendered page and extracted output.
2. Flag character boxes without corresponding ink and inspect accessibility text separately.
3. Review discrepancies manually, including legitimate accessibility annotations and tinted pages.

## Evidence

Tom Clancy describes conflicting earnings figures, off-page text and checks comparing character locations to pixels. The author reports tinted backgrounds as a false positive and incomplete coverage of inline substitutions.

## Open questions

Which legitimate documents would be incorrectly blocked by an automatic rejection?
