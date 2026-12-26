---
title: Compare file tools on identical edits with hidden checks
type: comparison
status: inbox
evidence: T1
sources:
  - https://github.com/y-times-y/ytimesy/blob/61bbb61d2d8636dfa0d20bec626e8c2465112246/evals/bash-only/make_tasks.py
  - https://github.com/y-times-y/ytimesy/blob/61bbb61d2d8636dfa0d20bec626e8c2465112246/evals/bash-only/README.md
  - https://ytimesy.com/blog/bash-only
tags: [evals, tool-use, cost, coding-agents]
applies_to: [ytimesy@61bbb61, gpt-6-astra, gpt-6.3-astra, opus-5.5, opus-5.6]
added: 2026-12-26
last_verified: 2026-12-26
verified_by: agent
---

In ytimesy's ten small editing tasks, all four models passed every run with either tool set. Removing dedicated read, write and edit tools while retaining Bash reduced mean input tokens by 20% to 38% per model. The experiment used ytimesy's harness. The effect in Codex is unknown.

## When to use

A harness already allows a sandboxed shell and can vary which optional file tools the model sees. Compare on a representative edit before changing defaults.

## Procedure

1. Prepare identical disposable copies of a small project. Pick a change where a broad replacement could silently alter a similar function. Keep the tests outside the agent's view.
2. Use the same model, effort, prompt, starting files, permissions and sandbox in fresh sessions. Alternate three runs per setup. Vary only the file tools and their descriptions. If the harness cannot hide tools, record any prompt-only trial separately.
3. Check both intended changes and unchanged neighbours. Compare the entire resulting file list and contents against the baseline, including new files. Reject unexpected changes.
4. Report passes out of three, input tokens and steps for each setup. Investigate any failure before comparing savings. Repeat on a different kind of edit before changing a shared setup.

## Evidence

The [published tasks and grader](https://github.com/y-times-y/ytimesy/blob/61bbb61d2d8636dfa0d20bec626e8c2465112246/evals/bash-only/make_tasks.py) include a case with 40 similar handlers. Tests exercise every handler across roles and limits even though only two should change. The shared guard checks hashes of pre-existing files outside the allowed set. It does not enumerate newly created paths. The file-list comparison above closes that gap locally.

The [results table](https://github.com/y-times-y/ytimesy/blob/61bbb61d2d8636dfa0d20bec626e8c2465112246/evals/bash-only/README.md) covers ten tasks, four models, two setups and three repetitions at medium effort, totalling 240 passes. The [author's breakdown](https://ytimesy.com/blog/bash-only) puts GPT-6.3 Astra at 18,360 versus 12,368 mean input tokens and 4.8 versus 3.5 steps. Across models the two-handler edit saved 44%, while a rename spanning 13 files saved 9%. These are reported results. We inspected the grader without rerunning the benchmark.

## Open questions

Does the difference persist for open-ended debugging or a harness with a dedicated patch tool? How much comes from shorter tool descriptions versus fewer steps?
