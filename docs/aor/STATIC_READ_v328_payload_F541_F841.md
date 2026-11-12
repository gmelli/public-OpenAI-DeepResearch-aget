# static, NOT EXECUTED

Run: ODR-R006 — v3.28 F541/F841 payload read.
Clock read: `Thu Nov 12 01:52:55 PST 2026` (`date`).
Base HEAD: `bd5f455ac4d2a6f5676239c186fb7a91678cb03f`.

This is a reading of local commit text and source bytes. No payload script,
linter, test, probe, or check was executed. No source change is proposed or
applied. Nothing here establishes a lint pass, a lint failure, or a diagnostic
count from a tool.

## Citation boundary: the named commit contains no F541/F841 citations

The complete message obtained with
`git show -s --format='%H%n%B' 6374cb4` identifies
`6374cb4d55b5e67d0ed4be17c732cac372632a2d`. Its body names the four payload
paths, their disposition, and historical verification claims. It contains
neither `F541`, `F841`, nor `--no-verify`, and supplies no lint file/line list.
Historical verification claims in that body were not re-run here.

The secondary records say otherwise:

- `sessions/SESSION_2026-07-29_v328_health_check.md:79` attributes an
  F541/F841 bypass rationale to a commit body.
- `sessions/SESSION_2026-07-29_v328_health_check.md:277-278` repeats the lint
  limitation and attribution.
- `.aget/evolution/L006_migration_closure_leaves_no_kb_surface.md:83-89`
  repeats the attribution in its corollary. It supplies no lint site either.

Those statements are evidence of what the records say, not a replacement for
an absent citation in the specified commit. Neither record was edited.

| Claimed citation family | File and line attributable to commit 6374cb4 | Static disposition |
|---|---|---|
| F541 | None supplied in the body; no historical site can be assigned | **not determinable by reading**: the required citation is absent from the named source. |
| F841 | None supplied in the body; no historical site can be assigned | **not determinable by reading**: the required citation is absent from the named source. |

There are zero F541/F841 citations in the named body to map individually.
This is a provenance discrepancy, not evidence that either pattern was absent
from the historical payload or that its lint state was clean.

## Separate observations of current bytes

These locations are useful current-source observations, **not** recovered
commit-body citations. F541 is used here as the label for an f-string without
replacement fields; F841 labels an assigned local that is never used. Actual
linter behavior, configuration, suppression, and historical diagnostics remain
unmeasured.

| Current source location | Pattern read from the bytes | Reading-only assessment |
|---|---|---|
| `scripts/check_initiatives.py:555` | `lines.append(f"Portfolio shape (D-IG-1, report-only):")` | **Shows the F541-shaped pattern**: the complete f-string has no replacement field. This is a source observation, not a linter result. |
| `scripts/check_initiatives.py:571-574` | Adjacent f-string fragments form `cap_note`; the first contains replacement fields and the alternate branch also interpolates a value. | The placeholder-free fragments at 572-573 do not by themselves show a wholly placeholder-free expression. No lint conclusion. |
| `scripts/study_topic.py:1606-1607` | The fragment beginning `use --no-floor` is adjacent to a fragment containing `suppressed` and `floor_val` replacement fields. | The whole adjacent expression has replacement fields. A fragment-only reading would misidentify the pattern. No lint conclusion. |
| `scripts/close_gate_check.py:1093-1094` | A placeholder-free suffix is adjacent to a fragment containing `len(hygiene)`. | The whole adjacent expression has a replacement field. No lint conclusion. |
| `scripts/wind_down.py:715-717` | Two placeholder-free suffix fragments follow a fragment containing `_recent.name`. | The whole adjacent expression has a replacement field. No lint conclusion. |

For F841, the historical variable names and sites are **not determinable by
reading** the named commit body: none are supplied. No arbitrary assignment
has been substituted for that missing evidence. The following current examples
show why an assignment alone is insufficient to assert an unused-local pattern:

| Current assignment | Current use visible in the same file | Reading-only assessment |
|---|---|---|
| `scripts/study_topic.py:1736` — `_kw_df`, `_kw_corpus` | `scripts/study_topic.py:1844-1845` | Both values are read in the JSON report branch; these are not examples of never-used locals. |
| `scripts/check_initiatives.py:430` — `cur` | `scripts/check_initiatives.py:487` | The value is read when building the report. |
| `scripts/close_gate_check.py:258` — `status_idx` | `scripts/close_gate_check.py:279-280` | The value is read to guard and select a status cell. |
| `scripts/wind_down.py:323` — loop binding `scope` | `scripts/wind_down.py:341` | The value is read into the nugget record; a loop binding alone is not an unused-local finding. |

This is a bounded set of inspected examples, not an exhaustive lint inventory
or a clean bill for any of the four files. Current locations do not establish
what a linter reported for the v3.28 payload.

## Current source identity

SHA-256 values from `shasum -a 256` identify the bytes to which the current
locations above refer. These hashes do not certify lint state or historical
payload equivalence.

| Relative path | SHA-256 |
|---|---|
| `scripts/study_topic.py` | `76b8549dcac10ab1dd1277175842752a35eff4ff6bc4ce37f362c2c31f7fd172` |
| `scripts/check_initiatives.py` | `e0479252540218bc5d06954aece8ae635203a9b7412c59a14e71d544e0ddb450` |
| `scripts/close_gate_check.py` | `0535097672016ed17a0def17cbca15a18f3a2108fb69982b4015ec4e89acffda` |
| `scripts/wind_down.py` | `1953be4fcd7b317fc98c71a77c993f5c30d82416840a00fd8e03ca118299b6cb` |

## Objective disposition

**ACCOUNTED-NOT-MET — historical citation-to-line mapping.** The requested
source contains no F541/F841 citations or lint sites. The static artifact is
complete, with that cause recorded and separate current-byte examples supplied.
No unavailable historical location or lint result has been invented. Reconcile
the attribution in the owner Aget's later review; the receipt, lesson, and
payload remain untouched in this run.
