# L009: A Reachability Count Can Pass on the Wrong Artifact (v3.38.0, v3.39.0, v3.39.1)

**Date**: 2026-12-21
**Type**: Lesson Learned
**Category**: Fleet Upgrade, Knowledge Reachability
**Classification**: Framework
**Status**: complete

---

## Summary

The migration-close reachability test asks for at least one search result that names the adopted
version. Measured on 2026-12-21, v3.38.0 and v3.39.1 returned zero, and v3.39.0 returned one result
that was not this Aget's evidence: a canonical framework specification that mentions v3.39.0 in its
own changelog. The count passed while the migration stayed unfindable. The test must check what the
result is, not only how many there are.

---

## Context

`scripts/study_topic.py --topic "<version>"`, run in an attended session before this lesson existed:

| Version | Migration commit | Count | What the result was |
|---|---|:-:|---|
| v3.38.0 | `8579500cf4dd6656f4335addcd9f8dee52b4c039` | 0 | nothing |
| v3.39.0 | `56f2a51064e356a63fe34c082a6ff8e59e32e470` | 1 | `AGET_FRICTION_SPEC.md` in the canonical framework copy; not migration evidence |
| v3.39.1 | `5573695` | 0 | nothing |

All three migrations were installed and tested by headless batch sessions. The v3.39.0 and v3.39.1
receipt sections say the reachability test was not run because it was outside the session's allowed
commands. The v3.38.0 receipt does not mention the test at all.

This is the fourth occurrence here. L006 (v3.28.0), L007 (v3.33.1) and L008 (v3.35.0, v3.36.0) each
repaired the gap after the fact, and each asked the next migration to do better.

---

## Key Finding

1. **Count is not identity.** The search also covers the canonical framework copy, so any framework
   document that names a version can satisfy "at least one artifact" for a receiver that recorded
   nothing. A pass needs a result in the receiver's own repository that names the migration commit or
   its receipt.
2. **A rule that the executing session may not run is not a control.** The batch session is where the
   migration closes, and its command list leaves the test out. Three lessons did not change that,
   because lessons do not alter the batch's command list or its payload.

---

## Implications

- At migration close, read the matched artifact. Accept it only if it is local and names the
  migration. Report a canonical-only match as "0 local", not as a pass.
- The lasting repair belongs in the migration kit: either let the batch write the version-named
  evidence and run the test, or have the search cover the receipts under `docs/` and `.aget/docs/`.
  Until then each release needs an attended follow-up like this one.
- Framework propagation: this lesson names a framework script and the migration procedure, so it
  qualifies for lesson-first filing through `/aget-file-issue`. **Filed** on 2026-12-21 with the
  owner's approval as `gmelli/aget-aget#3413`.
- **Correction (2026-12-21, at filing)**: the reachability rule is this repository's own
  (`AGENTS.md`, Migration Close). It was not found in framework core or the template. The framework
  defect is that `study_topic.py` counts canonical and local matches together without labelling them.
  Confirmed by a control at `0057029`: v3.39.0 returns 0 with no canonical copy in reach and 1 with it.

---

## Migration evidence for v3.39.1

- **Release identity**: the nine placed files at the migration commit have the same Git blob ids as
  the `v3.39.1` tag of `template-analyst-aget` (peeled `cfb6de407c97f81cb6e8ec4bb99a51080d5e5eb4`).
  Eight of them are also in core `aget` at its tag (peeled `59eb9c963466cf92a68655ad5f68048a6ea5e446`)
  and match there too. The eight merged files were not compared.
- **Executed, not just delivered**, in a throwaway clone: `capture_friction.py` logged a marked prompt,
  returned the same capture id for a repeated delivery without a second entry, ignored an unmarked
  prompt, and passed its self-test; the capture file stayed ignored by Git. After the capture file
  was deleted, the next capture was refused with a rollback message instead of starting a new file,
  which is the v3.39.1 recovery mark. `wind_down.py --force`
  exited 0 twice. For `friction_review_ext.py` only `--help` and the write path used by capture ran;
  its `review` and `triage` commands were not exercised outside the test suite.
- **Trunk parity**: `origin/main...main` was `0 0` at `0057029`, confirmed against GitHub, before the
  commit that adds this lesson.
- **Suite**: 707 passed, 2 skipped.

---

## Traceability

| Link | Reference |
|---|---|
| Trigger | Attended measurement on 2026-12-21; open item in `sessions/session_2026-12-21_v339b33911d_receiver_smoke.md` |
| Receipts | `.aget/docs/RECEIPT_v3.38.0.md`; `docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md` (v3.39.0 and v3.39.1 sections) |
| Governance | `AGENTS.md`, Migration Close |
| Precedents | L006, L007, L008 in this directory |

---

*L009: A Reachability Count Can Pass on the Wrong Artifact (v3.38.0, v3.39.0, v3.39.1)*
*Category: Fleet Upgrade, Knowledge Reachability*
