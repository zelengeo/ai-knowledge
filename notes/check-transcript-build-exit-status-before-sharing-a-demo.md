---
title: Check the transcript build result before sharing a coding demo
type: technique
status: inbox
evidence: T1
sources:
  - https://raw.githubusercontent.com/simonw/skills/0b3465d90b9aff06a860f5bfe9678ab56c60ecc3/video-transcript-page/scripts/build_page.py
  - https://raw.githubusercontent.com/simonw/skills/0b3465d90b9aff06a860f5bfe9678ab56c60ecc3/video-transcript-page/SKILL.md
  - https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/
tags: [codex, claude-code, skills, verification, screencasts]
applies_to: [simonw/skills@0b3465d]
added: 2026-12-30
last_verified: 2026-12-30
verified_by: agent
---

Simon Willison's transcript builder can write `index.html` and then exit 1. An agent preparing a screencast for review needs to report the build result alongside the page.

## When to use

A PR includes a demo recording and several caption files, or a coding agent has generated a walkthrough from an earlier recording.

## Procedure

1. Ask for the recording duration and the final cue time of each corrected subtitle file. Use a matching end time to shortlist takes. Check a distinctive on-screen identifier against the captions before choosing between ties.
2. Ask the agent to pair each important change with a timestamp and a frame showing the result. List uncertain words and claims with no visible evidence separately.
3. Require the builder's exit status and diagnostics from the same run as the page. A duplicate timestamp can overwrite the same image and still leave a readable page. Hold the draft on any error.
4. After a successful build, check that images load and that the frame at each disputed timestamp actually supports the narration. Keep the preview local until reviewed.

## Evidence

Willison describes iterating with Codex and Claude Code, then extracting the transcript workflow into a skill. At commit `0b3465d`, the skill matches corrected captions by end time and checks names against demo files. The builder collects problems including duplicate or decreasing frame times, missing images and empty alt text. It writes the HTML before testing that list and exiting 1 on problems. This is a source check. No video was processed here.

## Open questions

- How much trailing silence does the recording contain, and does it explain a gap after the last cue?
- Does the review system preserve the generating task's exit code when it attaches a preview?
