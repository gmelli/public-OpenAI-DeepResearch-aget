# L008: v3.35.0 and v3.36.0 Need Searchable Migration Evidence

**Date**: 2026-11-12
**Type**: Lesson Learned
**Category**: Fleet Upgrade, Knowledge Reachability
**Classification**: Framework
**Status**: complete

---

## Summary

The v3.35.0 and v3.36.0 migrations have durable receipt and commit evidence, but
neither version's reachability count has been measured under the current read
holds. Preserve version-named evidence on the evolution surface and track the
held measurement separately. Creating this lesson does not establish a positive
search result or complete migration closure.

---

## Context

`docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md` records:

| Version / attempt | Migration commit | Receipt disposition |
|---|---|---|
| v3.35.0 initial migration | `a9e801d8053b91d9f332be3a7ec01f2346c7cb4e` | REJECTED: delivery defects recorded |
| v3.35.0 repair | `e210251d097dfc508b9deb3c24a0a42cc14c7135` | BEHAVIOUR_VERIFIED; digest limitations recorded |
| v3.36.0 migration | `e3850acd0695b577b07c94174d916c79e8ba1193` | BEHAVIOUR_VERIFIED; digest limitations recorded |

The receipt's ODR-R001 migration-close counts section reports both reachability
counts as **Not measured**. The search can read inbox content and resolve sources
outside this copy, conflicting with that run's read scope. ODR-R002 is explicitly
authorized to create this lesson and index entry while `scripts/study_topic.py`
remains held for an attended session. No zero-result measurement is asserted.

---

## Key Finding

Verification, persistence, reachability, and trunk parity answer separate
questions. Git commits and an off-search receipt preserve provenance, while an
indexed, version-named L-doc supplies a surface intended for retrieval. The
surface's existence still needs an authorized search before a migration can claim
measured reachability. A held measurement has an unknown result, not zero.

This is a Framework lesson: the corrective rule applies unchanged to other
agents and domains, remains actionable without local identities, and improves
migration verification and deferral handling. It extends L006 and L007 with the
case where the required measurement is prohibited by the active read scope.

---

## Implications

- Record the adopted version, migration commits, receipt path, and remaining
  limitations together on a searched surface; keep its evolution index current.
- Preserve the distinction between a written artifact and a measured retrieval
  result. These v3.35.0 and v3.36.0 counts remain unverified in this run.
- Deferred: measure reachability for both versions and retain the results.
  Reason: the unattended run holds `scripts/study_topic.py` for an attended
  session. Unblock condition: an attended owner session authorizes the command's
  actual read scope. Controller: the owner session. Re-check at that session,
  before declaring migration reachability closed; repair further if a count is
  zero and repeat only within that authorization.
- Skill Step 4.5 propagation trigger is present because the lesson concerns the
  framework retrieval script and migration-close procedure. Lesson-first issue
  filing is deferred under this run's no-issue/no-network/no-message holds.
  Controller: the owner session; unblock condition: separately authorized
  filing through `aget-file-issue`; re-check when reviewing this committed
  lesson. No issue or review request was filed by this run.

---

## Traceability

| Link | Reference |
|---|---|
| Session | ODR-R002; `docs/aor/ODR-R002/RECORD_ODR-R002.md` |
| Trigger | Explicitly authorized v3.35/v3.36 reachability lesson; receipt's unmeasured counts |
| Receipt | `docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md` |
| Governance | `AGENTS.md`, Migration Close: Reachability and Trunk-parity rows |
| Precedents | `.aget/evolution/L006_migration_closure_leaves_no_kb_surface.md`; `.aget/evolution/L007_v3331_migration_reachability.md` |
| Authoring procedure | `.claude/skills/aget-record-lesson/SKILL.md`, read as text; classification before writing, next ID read from index, lesson and index written together |

---

*L008: v3.35.0 and v3.36.0 Need Searchable Migration Evidence*
*Category: Fleet Upgrade, Knowledge Reachability*
