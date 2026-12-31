---
title: Strict MCP requires a fresh screenshot after human input
type: tool
status: inbox
evidence: T1
sources:
  - https://strict.ai/features/computer-use
  - https://strict.ai/blog/macos-computer-use-mcp
  - https://strict.ai/blog/peer-to-peer-mac-screen-sharing
tags: [codex, claude-code, mcp, computer-use, testing]
applies_to: [strict-mcp, macos@26+]
added: 2026-12-31
last_verified: 2026-12-31
verified_by: agent
---

Strict documents two conditions for resuming remote Mac input after a person takes over. The screen must become idle and the agent must capture it again. Retrying a click after a delay can target a different control.

## When to use

Review a Codex or Claude Code trace from Strict's computer-use server when a person and an agent share a desktop.

## Procedure

1. Find the last full screenshot, the target display and the intended control. A zoomed crop still uses the full image's coordinates.
2. At a pause for human input, discard queued coordinates. Treat a wait as elapsed time only.
3. Check that the next input follows a fresh screenshot of the same display after the pause. Locate the control again. If its identity is unclear, stop for confirmation.
4. For a harmless test, move an empty editor window during the pause. Check whether the next click lands inside the relocated editor. Record the order of tool calls as well as the final screen.

## Evidence

The [tool table](https://strict.ai/features/computer-use) defines the coordinate system and the post-pause capture requirement. The [engineering example](https://strict.ai/blog/macos-computer-use-mcp) shows a ten-second wait in one refusal. The [screen sharing measurements](https://strict.ai/blog/peer-to-peer-mac-screen-sharing) time video encoding and decoding. They provide no evidence about successful agent recovery. No live session was tested.

## Open questions

Does a display change invalidate a pending action even without a human input event?
