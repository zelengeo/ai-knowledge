---
title: Check the Gmail MCP endpoint before assuming send support
type: tool
status: inbox
evidence: T1
sources:
  - https://developers.google.com/workspace/guides/mcp-server-tools?hl=en
  - https://developers.google.com/workspace/gmail/api/guides/quotas?hl=en
  - https://techstackups.com/articles/google-workspace-ai-agents-mcp/
tags:
  - mcp
  - gmail
  - permissions
applies_to:
  - gmail-mcp
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

Google’s Gmail MCP table lists send_message for /mcp/v1 only. A draft capability alone cannot establish that an agent can send.

## When to use

Scoping a draft-only email workflow or debugging a missing action.

## Procedure

1. Identify the endpoint and inspect its advertised tools without sending a message.
2. Check account eligibility and authorization separately. Keep sending behind an explicit human decision.

## Evidence

The Workspace tool table identifies the endpoint restriction and the Gmail quota table lists the operation. These references supersede a blanket inference from the linked headline. A listed tool does not demonstrate access for any particular client.

## Open questions

Which operations does the configured client actually expose?
