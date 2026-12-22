---
title: Compare code graph queries with file search on caller tracing
type: tool
status: inbox
evidence: T1
sources:
  - https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner
tags:
  - mcp
  - context
  - code-search
applies_to:
  - spannercg
added: 2026-12-22
last_verified: 2026-12-22
verified_by: agent
---

SpannerCG exposes symbol, caller and cross-repository relationships to coding agents through MCP.

## When to use

An agent reads dozens of files to determine the impact of a signature change.

## Procedure

1. Pick a known call chain and fix the repository revision and model effort.
2. Compare ordinary search with targeted graph queries. Record missed callers, tokens, tool calls and index cost.
3. Check the final list against source, including dynamic dispatch and generated code.

## Evidence

Google describes internal comparisons and reports maxima of 50% fewer tokens and 65% fewer tool calls. The post does not supply enough per-task results to predict an average. Compare [a separate graph evaluation](code-graph-memory-ties-plain-claude-code.md).

## Open questions

Does the index include the uncommitted changes under review?
