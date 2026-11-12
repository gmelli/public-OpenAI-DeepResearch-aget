# NOT FILED

Run: ODR-R006 — tracker re-title draft.
Clock read: `Thu Nov 12 01:55:17 PST 2026` (`date`).
Destination: **private fleet tracker issue 1872**.

| Remote fact | State in this run |
|---|---|
| Issue status | Not measured: network held |
| Duplicate check | Not measured: network held |
| Current title and body | Not measured: network held |

This is a local draft for the owner Aget's later review and use. No issue was
opened, edited, or commented on. The baseline below comes from local historical
records and does not assert the current remote wording.

## Proposed title

**Duplicate approval prompt rendered 3–6× for one execution across approval surfaces (N=3 sessions)**

## Proposed title and body delta

| Element | Historical wording or scope described by local records | Proposed change |
|---|---|---|
| Permission surface | Bash approval prompts | Any approval prompt; explicitly include the observed Bash and Skill surfaces. |
| Observed multiplicity | 3–4× for one execution | 3–6× for one execution. This is the recorded observed range, not a guaranteed bound. |
| Evidence count | Earlier cumulative count of N=2 sessions | Recorded cumulative N=3 sessions. Keep session count distinct from render count. |
| Placement | Extension evidence was carried in corroboration comments while the title stayed narrower | Put the wider scope and observed range in both the title and the main body. |

Apply these as focused replacements/additions to the existing issue after an
authorized later comparison with its current text. The existing body was not
retrieved here, so this is a proposed semantic delta, not a patch against an
assumed remote revision.

## Proposed body text

The same approval prompt can be rendered repeatedly for one requested
execution. Scope this issue to **any approval prompt**, including Bash command
approvals and Skill invocation approvals. Bash and Skill are the surfaces
supported by the cited local evidence; other surfaces have not been measured
in this draft.

The locally recorded observed range is **3–6 renders for one execution**,
with a **cumulative N=3 sessions** reported by the historical harvest. In the
named session, a Bash approval for a push was recorded at three renders, and a
Skill invocation approval was recorded at six renders. These are reports of
duplicate prompt display for single executions, not evidence of repeated
command or Skill execution.

Expected behavior: one pending approval is presented once for its underlying
request. A change of permission surface should not cause redundant displays of
the same pending approval.

Keep the Bash example and add the Skill example to the same issue. Widen the
main description and title from the narrower Bash-only, 3–4× framing to the
cross-surface, 3–6× observation. The local records treat the added Skill
observation as corroboration of the existing duplicate-render class.

Evidence, paraphrased with local pointers:

- `sessions/FRICTION_LEDGER.md:45-49` records the earlier narrower scope and
  cumulative count, and the local session's corroborating disposition.
- `sessions/FRICTION_LEDGER.md:98-108` records the six-render Skill observation,
  its relation to the Bash example, and why the narrower description misses it.
- `sessions/FRICTION_LEDGER.md:109-112` records the proposed widening of both
  surface scope and observed range, with cumulative N=3 sessions.
- `sessions/SESSION_2026-07-29_v328_health_check.md:114` records the cumulative
  count increasing from two sessions to three.
- `sessions/SESSION_2026-07-29_v328_health_check.md:167-168` records the concrete
  three-render Bash and six-render Skill examples.
- `sessions/SESSION_2026-07-29_v328_health_check.md:205` records the remaining
  title/body scope gap despite the extension evidence in the discussion.

Issue status: **Not measured: network held**.
Duplicate check: **Not measured: network held**.

## Evidence limits and objective disposition

The ledger is cited by line and paraphrased; its prompt transcript is not
reproduced. N=3 is the historical cumulative session count reported by the
named records. This run did not reconstruct three session transcripts or
perform a fresh reproduction. The two concrete events above belong to the
same named session and do not independently establish three sessions.

The historical dedup disposition is recorded evidence, not a fresh duplicate
check or a statement that the issue remains open. No current remote title,
body, status, comment, or duplicate search has been measured.

**MET — local re-title draft.** Proposed title and body delta widen Bash to any
approval prompt and 3–4× to the recorded 3–6× range, with cumulative N=3 clearly
qualified and local evidence pointers supplied. Filing and remote measurement
remain outside this run's authorization. The owner Aget controls later review
and use; re-check the remote text, status, and duplicates in that later session
if network access and tracker changes are then authorized.
