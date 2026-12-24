---
title: Compare an agent port on shared inputs before counting matches
type: technique
status: inbox
evidence: T1
sources:
  - https://github.com/anthropics/rattle/blob/3237c14/rattle/library/core/src/str/parse_float/powers.rt
  - https://github.com/fastfloat/fast_float/blob/v9.0.2/include/fast_float/fast_table.h
  - https://github.com/anthropics/rattle/blob/3237c14/rattle/NOTICE
  - https://www.garygitton.com/notes/rattle-lineage-audit
tags: [review, codex, verification, porting]
applies_to: []
added: 2026-12-24
last_verified: 2026-12-24
verified_by: agent
---

Two tables in different languages can look alike and still disagree on a contiguous range. A read-only comparison of Rattle and fast_float found 624 exact matches, 27 differences and 17 entries present only in Rattle.

## When to use

Review an agent port of a parser, lookup table or numeric routine where formatting and storage width changed.

## Procedure

1. Pin both revisions. Ask the reviewer to identify the key range, element width and word order in each source before comparing values.
2. Normalize each row to the same width. For this pair, join the two fast_float words high half first, padding each to 16 hex digits. Remove the separator from each Rattle literal.
3. Join by exponent. Count identical values, differing values and keys unique to either side. Require the counts to reconcile with both table sizes.
4. Ask for the first and last differing keys, signed deltas and a test at each boundary. Check the rounding contract before proposing any edit.

## Evidence

[Rattle at 3237c14](https://github.com/anthropics/rattle/blob/3237c14/rattle/library/core/src/str/parse_float/powers.rt) stores 668 entries for exponents -342 through 325. [fast_float v9.0.2](https://github.com/fastfloat/fast_float/blob/v9.0.2/include/fast_float/fast_table.h) stores 651 pairs for -342 through 308. Comparing the literal values as integers gave 624 equal pairs. For every exponent from -27 through -1, the Rattle integer was one smaller. Exponents 309 through 325 occur only in Rattle. No upstream code ran.

[Gitton’s audit](https://www.garygitton.com/notes/rattle-lineage-audit) reported 653 matches out of 668. That count did not reproduce with these revisions. The [Rattle notice](https://github.com/anthropics/rattle/blob/3237c14/rattle/NOTICE) describes side-by-side review and lists three neighbouring parser files under fast_float. Shared numerical values alone cannot establish provenance or a parsing defect.

## Open questions

Which fast_float revision and matching rule produced the published count? Do the consumers of these tables handle the rounding difference equivalently?
