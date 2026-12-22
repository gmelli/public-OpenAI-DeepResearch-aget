# FILED as `gmelli/aget-aget#3413` on 2026-12-21 via /aget-file-issue (routing_mode: lesson_first)

The filed text corrects this draft and supersedes it. The draft presents the reachability test as a
framework test. A search on filing day found the rule only in this repository's `AGENTS.md`. The
framework defect is narrower: `study_topic.py` counts canonical and local matches together without
labelling them. The original draft is kept below.

---

**Title:** Migration reachability test passes on a canonical document that is not the receiver's evidence

**Destination proposed:** `gmelli/aget-aget`. **Substrate:** L009 in this repository.

## Problem

The migration-close reachability test passes when `study_topic.py --topic "v<version>"` returns at
least one artifact. The search also covers the canonical framework copy. Any framework document that
names the version therefore satisfies the test for a receiver that recorded nothing.

Batch migration sessions also cannot run the test, because their allowed commands leave it out. The
receipt says "not run" and no later step picks it up.

## Evidence (measured 2026-12-21, before any repair)

| Version | Count | Match |
|---|:-:|---|
| v3.38.0 | 0 | none |
| v3.39.0 | 1 | canonical `AGET_FRICTION_SPEC.md`, whose changelog names v3.39.0 |
| v3.39.1 | 0 | none |

The same gap was repaired after the fact in L006 (v3.28.0), L007 (v3.33.1) and L008 (v3.35.0 and
v3.36.0), so this is the fourth occurrence at one receiver.

## Proposed change

1. Report local and canonical matches as separate counts, and let only local matches satisfy the test.
2. Let the migration kit write one version-named evidence entry on a searched surface, or have the
   search cover receipts under `docs/` and `.aget/docs/`.
3. Add the test to the batch's allowed commands, so the session that closes the migration can run it.

## Duplicate check

Titles searched on 2026-12-21 for "study_topic reachability", "reachability V-test canonical",
"migration close reachability" and "study_topic canonical false". No issue names this defect.
Related: `#2749` (extra canonical spec tiers) and `#2777` (the "novel topic" verdict). Issue bodies
were not all read.
