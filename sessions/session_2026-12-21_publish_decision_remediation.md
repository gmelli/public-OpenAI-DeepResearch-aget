---
date: 2026-12-21
aget_version: "3.39.1"
agent_name: "public-OpenAI-DeepResearch-aget"
theme: "PUBLISH DECISION, THEN REMEDIATION BATCH"
closed_by: aget-close-session/1.0.0
status: completed
time_box_minutes: 30
pending_work: []
---

# Session 2026-12-21: publish decision, then remediation batch

## Summary

The owner decided to publish commits `9306a54` and `994d55d`. The decision is recorded in `fa89f75` on
the local branch `decision/publish-33911d`. The push happened outside this session: GitHub `main` read
`00570293a10e5387f65b45cee0fc0df02d183469` when the second part began. The owner then ordered a batch of
remediations and enhancements with a two-hour ceiling, followed by this close.

**Outcome changed; measurement improved.** Gated acts still owed are listed under Pending Work.

## What was done

| Commit | Change |
|---|---|
| `b4dac82` | Lesson L009. v3.38.0, v3.39.0 and v3.39.1 can now be found by search. The `updated` date in `.aget/version.json` now matches the v3.39.1 install |
| `5da750b` | README says the research engine is a design whose code is not here. Dead links, the failing install step and the v3.33.1 label are gone |
| `75fb28a` | Carry-forward items CF-02, CF-03, CF-04, CF-05 and CF-10 closed with measured results |
| `444e7d3` | The research backlog names a skill that exists |
| `7238ba3` | Two patches for protected files and one issue draft. Not applied, not filed |

## Verification

- Full suite on the changed tree: 707 passed, 2 skipped, the same as before the work.
- The same result with both patches applied, in throwaway clones.
- Migration close for v3.39.1: reachability 1 local result (was 0). Trunk parity was `0 0` before these
  commits. The delivered capture and wind-down scripts were run in a clone.
- Health check: WARNING, 12 of 13 passed, 1 skipped. Unchanged; see OBS-1 and OBS-2.
- `main` is now ahead of GitHub by this session's commits. Lift condition: the owner's push approval.

## Key decisions

- The first part's rule against commits on `main` protected a pending push. It was treated as ended only
  after GitHub was seen to hold the same head.
- `AGENTS.md` and `.claude/settings.json` were not edited. Receipts treat them as written by the owner.
- The licence line was left alone. Which licence applies is the owner's call.

## Retrospective

**What went well**
- Reading the matched artifact, not just the count, exposed the false pass for v3.39.0.
- Searching the framework tracker first avoided two duplicate issues.
- Each change has its own commit, so any one can be reverted alone.

**What we learned**
- Three lessons asked for reachable migration evidence and the gap came back each time. The migration
  batch cannot run the test, so the repair belongs in the migration kit (L009).
- A public README can describe code that was never committed without any check noticing.

**What was missing**
- No check compares README commands, imports and links with the repository.
- `scripts/record_invocation.py` is absent, and `wind_down.py` wrote no stub, as in earlier sessions.

## Observations (--observations)

| ID | Observation | Route |
|---|---|---|
| OBS-1 | The health WARNING comes from four gaps in `specs/AGET_PROJECT_PLAN_SPEC.md`, which is byte-identical to the local canonical copy | Already tracked: `gmelli/aget-aget#2614`. A local edit would only create drift |
| OBS-2 | The unnamed skipped check in the wind-down output is the reliance manifest, which is not required here | Answers OBS-2 of the receiver-smoke note |
| OBS-3 | The capture hook uses a relative path. Run from a subfolder it exits 2, which Claude Code treats as a block on the prompt. The v3.39.1 template already has the safe form | Patch drafted. Tracked: `gmelli/aget-aget#2093` |
| OBS-4 | README has said MIT since 2025-10-03. The v3.36.0 migration added an Apache 2.0 `LICENSE` on 2026-10-11 | Owner decision |
| OBS-5 | `src/core`, `src/apis` and `src/agents` import modules that were never committed | Owner decision: build the engine or remove the stubs |
| OBS-6 | The GitHub repository description still says v2.5.0 | Owner decision; it is an outward edit |
| OBS-7 | `governance/SCOPE_BOUNDARIES.md` still holds the placeholder "[Define primary domain]" | Owner input needed |
| OBS-8 | `CHANGELOG.md` stops at 3.33.1. It is the template's file, so it was not edited | Framework template |
| OBS-9 | `test_identity_no_conflation_with_directory_name` fails in any clone whose folder has another name | Know this before reading a clone's test result |
| OBS-10 | `wake_up.py` reads pending items only under a heading containing `Pending Work`, with that capitalisation. `## Pending work` gives zero items and no warning. Under the right heading, a numbered list gives only its first item, and a placeholder such as "None." is shown as an item. This note hit the first and the last | Candidate framework issue; not checked for duplicates |

## Session Friction

| Event | Class | Note |
|---|---|---|
| A shell alias broke the first commit script | avoidable | Nothing had run. Rerun under `bash` |
| An interactive `rm` alias left the probe fixture in the clone | avoidable | Removed with `rm -f`; it never reached this repository |
| A lost exit code made one wind-down check repeat | avoidable | Ran in the clone only |
| A clone named `clone` produced a false test failure | avoidable | Confirmed with an unpatched control clone |
| The close skill asks for a file-search tool this harness lacks | structural | Same as OBS-4 of the receiver-smoke note |

## Addendum: both patches applied

After the close, the owner answered "Apply both". This supersedes the statements above that the two
protected files were not edited.

| Commit | Change |
|---|---|
| `1129447` | `.claude/settings.json`: the capture hook finds its script from any folder |
| `d753e0f` | `AGENTS.md`: table repaired, stale lines removed, reachability rule tightened |

- Full suite with both patches: 707 passed, 2 skipped.
- The hook command as stored exits 0 from the root, `docs` and `.aget/evolution`. The old one exits 2 from `docs`.
- Not tested: the hook firing inside the live app.

## Addendum: pushed, and the L009 issue filed

- The owner approved the push. GitHub `main` went from `0057029` to `c2b2a9d` (10 commits).
- The owner approved the filing. L009 is `gmelli/aget-aget#3413`, with the draft's framing corrected first.
- The owner chose Apache 2.0. The README line now matches `LICENSE`. This settles OBS-4.
- Nothing from this session is pending.
