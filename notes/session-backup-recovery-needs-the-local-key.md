---
title: Test session recovery before replacing a development machine
type: tool
status: inbox
evidence: T1
sources:
  - https://session-vault.dev/
tags:
  - claude-code
  - recovery
  - privacy
applies_to:
  - session-vault
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

Session Vault documents a locally generated key as a separate requirement for restoring saved Claude Code transcripts.

## When to use

Planning a machine replacement or a clean OS reinstall.

## Procedure

1. Check which sessions may be backed up and what metadata would leave the machine.
2. Verify that the recovery key is available in approved secure storage outside the machine being replaced.
3. Test recovery with a harmless sample before depending on it. Keep keys and private transcripts out of Git.

## Evidence

The vendor describes encrypted transcripts and separately retained project, path and session identifiers. It states the service cannot recover a lost key. These are vendor claims with no independent recovery test here.

## Open questions

Can a clean test account recover a sample and identify its original repository?
