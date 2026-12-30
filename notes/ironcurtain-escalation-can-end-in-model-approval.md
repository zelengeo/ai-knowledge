---
title: IronCurtain can route an escalated tool call to a model before a person
type: tool
status: inbox
evidence: T1
sources:
  - https://raw.githubusercontent.com/provos/ironcurtain/970f01df6cf18e1c3fb5246e40760aca70d08565/src/trusted-process/auto-approver.ts
  - https://raw.githubusercontent.com/provos/ironcurtain/970f01df6cf18e1c3fb5246e40760aca70d08565/CONFIG.md
  - https://raw.githubusercontent.com/provos/ironcurtain/970f01df6cf18e1c3fb5246e40760aca70d08565/DEVELOPER_GUIDE.md
  - https://github.com/provos/ironcurtain
  - https://blog.github.com/security/niels-provos-on-bcrypt-honeypots-ai-agents-and-imagining-how-things-go-wrong/
tags: [codex, claude-code, mcp, permissions, unattended]
applies_to: [ironcurtain@970f01d]
added: 2026-12-30
last_verified: 2026-12-30
verified_by: agent
---

In IronCurtain, an escalation records a policy decision. With optional auto-approval enabled, a model can authorize the call before a person sees a prompt. Check the final decision maker when auditing an agent run.

## When to use

You need to establish who approved a tool call in a Docker session running Codex or Claude Code through IronCurtain.

## Facts

- The configuration reference defaults `autoApprove.enabled` to false. Selecting a model for that role alone leaves it disabled.
- The terminal multiplexer captures command-mode input on the host. Its guide describes a trusted source marker and a 120-second window. Ordinary keystrokes inside the container lack that provenance.
- The matcher receives the latest user message, tool, reason and selected resource identifiers. It can approve or defer to a human. An empty message, invalid response or model error takes the latter path.
- A reviewer should record the effective setting, input source and age, and final disposition separately. A log line saying only "escalated" leaves the approver unknown.

## Evidence

The GitHub interview describes policy compilation. IronCurtain's own [configuration reference](https://raw.githubusercontent.com/provos/ironcurtain/970f01df6cf18e1c3fb5246e40760aca70d08565/CONFIG.md) and [terminal guide](https://raw.githubusercontent.com/provos/ironcurtain/970f01df6cf18e1c3fb5246e40760aca70d08565/DEVELOPER_GUIDE.md) describe the separate approval step. At `970f01d`, the matcher enforces a two-value output schema. Its prompt asks the model to reject vague consent. That instruction does not establish how reliably the model classifies intent. This was a source review only.

## Open questions

- Does the audit export distinguish a model approval from a human decision and a session exception?
