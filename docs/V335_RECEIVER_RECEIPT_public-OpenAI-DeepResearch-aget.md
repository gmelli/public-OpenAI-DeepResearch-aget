# v3.35.0 Receiver Receipt — public-OpenAI-DeepResearch-aget

| Field | Value |
|---|---|
| Attempt | `v335-b1-OpenAI-DeepResearch-aget-20260927` |
| Member | `public-OpenAI-DeepResearch-aget` |
| Route | a1 + b1-with-sources, batch 1 |
| Date | 2026-09-27 |
| Operator | headless session launched by `private-supervisor-AGET` on the principal's authorization |
| Pre-migration HEAD (rollback reference) | `cd4ef837a1da04c0c5e5b9eb3afbe993d95d5412` |
| Version | 3.34.0 → 3.35.0 |

## Release pins

| Surface | Tag | Peeled commit |
|---|---|---|
| core `aget-framework/aget` | v3.35.0 | `1ffc358a9c97143532af6ad06740e60c16afa6f3` |
| `template-analyst-aget` | v3.35.0 | `889e39f46be51d93cc84b36b0f9d5d78086d6c33` |

This session did not verify the tags itself. Payload bytes were read from the supervisor's staging directory (`private-supervisor-AGET/workspace/.tmp/v335_batch1_stage/`), which the supervisor says holds the exact release bytes at these pins.

## Step-3 payload

sha256 column: **not computed.** The `shasum -a 256` call was refused by the session allowlist. Under the dispatch rules a refused call is final, so no other digest tool was tried. Instead, each installed file was compared byte-for-byte against its staged source with `git diff --no-index --stat`. Empty output means identical.

| Path | Action | Source | sha256 after | Byte comparison with source |
|---|---|---|---|---|
| `scripts/propose_actions_classify.py` | WRITE (new at this seat) | template-analyst-aget | not computed (refused) | identical |
| `scripts/propose_actions_handoff_scan.py` | WRITE (new) | template-analyst-aget | not computed (refused) | identical |
| `scripts/study_topic.py` | MERGE (no change to file) | template-analyst-aget | not computed (refused); file unchanged from `cd4ef83` | differs only by the kept receiver lines (see Preservation) |
| `specs/AGET_PROJECT_PLAN_SPEC.md` | WRITE (2 changelog lines differed; applied as edits) | template-analyst-aget | not computed (refused) | identical |
| `tests/test_close_authorization_guard.py` | WRITE (new) | core aget | not computed (refused) | identical |
| `tests/test_propose_actions_classify_hardening.py` | WRITE (new) | template-analyst-aget | not computed (refused) | **differs by 3 bytes**: line 46 is a blank docstring line that should hold 3 spaces; the Write/Edit tools strip trailing whitespace, and shell file writes are forbidden in this session. Whitespace-only, inside a docstring, no effect on any test |
| `tests/test_propose_actions_handoff_scan.py` | WRITE (new) | template-analyst-aget | not computed (refused) | identical |
| `tests/test_propose_actions_outcome_gating.py` | WRITE (new) | template-analyst-aget | not computed (refused) | identical |
| `tests/test_propose_actions_step_2_7.py` | WRITE (new) | template-analyst-aget | not computed (refused) | identical |

Step-4 carriers:
- `.aget/version.json`: `aget_version` changed 3.34.0 → 3.35.0, and one `migration_history` entry was appended (version 3.35.0, date 2026-09-27, route "batch 1, attempt v335-b1-OpenAI-DeepResearch-aget-20260927").
- `manifest.yaml`: line 3 changed from `version: 3.34.0` to `version: 3.35.0`. Nothing else in the file was touched.

## Protected files (written by the principal, not edited here)

These were already modified in the working tree when the session began. They are staged in this commit unedited.
- `.claude/skills/aget-check-evolution/SKILL.md`
- `.claude/skills/aget-propose-actions/SKILL.md`
- `.claude/skills/aget-record-lesson/SKILL.md`
- `.claude/skills/aget-record-observation/SKILL.md`
- `AGENTS.md` (reads `@aget-version: 3.35.0`)

## Tests (`python3 -m pytest -q`)

| | Passed | Failed | Errors | Skipped | Subtests passed |
|---|---|---|---|---|---|
| Before (step 2) | 569 | 0 | 0 | 2 | 2 |
| After (step 5) | 628 | 2 | 4 | 2 | 2 |

- **Failing test ids before:** none.
- **Failing or erroring test ids after.** All six are in test files installed by this migration. None of the 569 baseline tests regressed.
  - FAILED `tests/test_close_authorization_guard.py::test_principal_go_close_is_attributed_with_pointer`
  - FAILED `tests/test_close_authorization_guard.py::test_principal_go_without_pointer_fails_check_a`
  - ERROR `tests/test_propose_actions_step_2_7.py::test_fixture_loads_three_actions`
  - ERROR `tests/test_propose_actions_step_2_7.py::test_per_action_classification_matches_expected`
  - ERROR `tests/test_propose_actions_step_2_7.py::test_positive_pairing_satisfied`
  - ERROR `tests/test_propose_actions_step_2_7.py::test_negative_unmet_surfaces_friction`

**Causes.** Both are delivery defects, not receiver drift.
1. **Missing companion fixture.** `test_propose_actions_step_2_7.py` reads `tests/fixtures/l980_session_2026_05_21_action_batch.json`. That file is absent at this seat, is not in the step-3 list, and is not in the staging directory. The fixture-backed tests error with `FileNotFoundError`.
2. **Test and script version skew.** `tests/test_close_authorization_guard.py` comes from core. Its two 2026-09-19 regression tests expect a principal-GO branch in `scripts/close_authorization_guard.py`. This seat's guard is byte-identical to the staged `template-analyst-aget` copy (`git diff --no-index`: empty), and that copy lacks the branch. The observed result was `['agent-autonomous close, no irreversible consequence — allowed']` and PASS where FAIL was expected. The step-3 note "paths not listed are already current" therefore does not hold for the guard against the core test.

## Behaviour evidence (step 5)

Targeted run: `python3 -m pytest -q -rA` over the five installed test files gave **59 passed, 2 failed, 4 errors**.

**Credited capability (M-3.35-1: deferral scan plus outcome gating).** All 17 tests in `test_propose_actions_handoff_scan.py` and all 11 in `test_propose_actions_outcome_gating.py` pass.
- **Capability shown:** `tests/test_propose_actions_handoff_scan.py::test_untracked_handoff_is_a_candidate_and_matches` and `::test_recent_committed_handoff_matches`. The scan finds untracked handoffs and handoffs committed inside the window, and reports MATCHED. The outcome-gating capability is shown by `tests/test_propose_actions_outcome_gating.py::test_gated_outcome_step_listed_passes`.
- **Rejection path shown:** `tests/test_propose_actions_handoff_scan.py::test_not_a_git_repository_is_unavailable_not_clean` returns UNAVAILABLE, not a clean scan. `::test_git_that_cannot_run_is_unavailable_exit_2` exits 2, not 1. `tests/test_propose_actions_outcome_gating.py::test_gated_outcome_step_must_be_listed_as_a_decision` returns UNMET, and `::test_malformed_batch_is_refused_not_passed` returns UNAVAILABLE.
- **Classifier hardening:** all 16 tests in `test_propose_actions_classify_hardening.py` pass. These include the rejection-path test `test_two_writes_on_one_artifact_do_not_pass_the_gate` (UNMET) and `test_malformed_batch_does_not_report_pass` (exit 3).

**Close-authorization guard.** 8 of 10 pass. The rejection path works for the pre-existing checks: `tests/test_close_authorization_guard.py::test_v323_voided_close_fails` and `::test_check_a_fires_when_pointer_removed` both return FAIL. The principal-GO branch is **not** present (cause 2 above).

**Not run.** The release smoke probes are not recorded: the `--self-test` runs, `close_gate_check.py --help`, the fixture-plan gate probe, and `wake_up.py`. The dispatch forbids running scripts, and the fixture-plan probe needs a temp-file redirect, which is also forbidden. The M-3.35-3 close-gate fixture probe is unverified at this seat.

## Preservation

- `scripts/study_topic.py` (MERGE): the release copy differs from ours only inside `_resolve_canonical_spec_roots`. Every differing line on our side is receiver-owned: 32 lines by `git diff` count, against the supervisor's figure of 25. They cover:
  - the early return once an explicit declaration resolves;
  - `study_topic.canonical_root` config support, with a legacy top-level key and relative-path resolution against the agent root;
  - the bounded `aget-framework/aget` portfolio layout, which replaces enumeration of the grandparent directory.
  The release has no changes outside that region, so there was nothing to take. All receiver lines are kept and the file is unchanged from `cd4ef83`.
- `specs/AGET_PROJECT_PLAN_SPEC.md`: the only difference from the release was two changelog lines (`gmelli/aget-aget#1180` → `internal tracker #1180`, the release's hygiene commit 4b93592). The release text was taken. There were no receiver extensions to keep.
- No other path was touched.

## Limitations

- sha256 digests are not recorded (shasum refused). Identity was established by byte comparison instead.
- `tests/test_propose_actions_classify_hardening.py` is 3 whitespace bytes off the release (tool limitation, see table).
- Two delivery defects produce 6 new non-passing tests (missing fixture; test and guard version skew).
- Smoke probes were not run (scripts forbidden in this session). Tag objects were not verified by this seat.
- `@aget-canonical-specs` in AGENTS.md still reads `v3.33.1`. AGENTS.md is protected and was not edited here.
- Trunk parity: this is a local commit only and has not been pushed. That is the authorized divergence, lifted by the supervisor's separate push step.
- The L006 reachability V-test (`scripts/study_topic.py --topic "v3.35.0"`) was not run, because scripts are forbidden.

## Rollback

`git revert <migration commit>`. The pre-migration reference is `cd4ef837a1da04c0c5e5b9eb3afbe993d95d5412`. Do not reset shared history.

## Terminal

**REJECTED**

Reason: the credited capability (M-3.35-1) and its rejection paths pass. However, the release's own acceptance bar ("no new receiver test failures against the baseline") fails. The delivered test set adds 2 failures and 4 errors, caused by two blocking delivery defects: a missing `tests/fixtures/l980_session_2026_05_21_action_batch.json`, and a core `test_close_authorization_guard.py` shipped against a template guard without the principal-GO branch. The install is committed locally for the supervisor's check. Re-evaluate once the release supplies the fixture and a guard that matches the test.

---

## Attempt v335-b1-OpenAI-DeepResearch-aget-20260927-repair (repair)

| Field | Value |
|---|---|
| Attempt | `v335-b1-OpenAI-DeepResearch-aget-20260927-repair` |
| Route | a1 + b1 route-b-restricted-hooks (detective), batch 1 |
| Date | 2026-09-28 |
| Operator | headless session launched by `private-supervisor-AGET` on the principal's authorization |
| Rollback reference (previous attempt) | `a9e801d8053b91d9f332be3a7ec01f2346c7cb4e` |
| Release pins | core `aget-framework/aget` v3.35.0 = `1ffc358a9c97143532af6ad06740e60c16afa6f3`; `template-analyst-aget` v3.35.0 = `889e39f46be51d93cc84b36b0f9d5d78086d6c33` (not re-verified by this seat) |

### Repaired files (placed by the principal's apply script; not edited in this session)

| Path | Source | Git blob after (`git hash-object`) | Expected release sha256 (prefix) |
|---|---|---|---|
| `scripts/close_authorization_guard.py` | core `aget` | `546547ea0912276af502ae93be96a597f5971046` | `8bc4f5f9d1b5` |
| `tests/test_propose_actions_classify_hardening.py` | template-analyst-aget | `032564e67ceeb5e6b73aa6ba65a6082d361d28e2` | `132e931f25ea` |
| `tests/fixtures/l980_session_2026_05_21_action_batch.json` | template-analyst-aget | `753334ee2d3497e8d4962aa9fb7b5d899b874cdc` | `f325660825f5` |

- `git diff` of `tests/test_propose_actions_classify_hardening.py` against `a9e801d` shows only line 46: the blank docstring line now holds the 3 spaces. This fixes the 3-byte defect recorded above.
- `scripts/close_authorization_guard.py` against `a9e801d`: 38 insertions and 3 deletions (the core principal-GO branch).
- The fixture is new at this seat.
- No other path was touched. Protected files, version carriers and `scripts/study_topic.py` were not edited.

### Tests (`python3 -m pytest -q`)

| | Passed | Failed | Errors | Skipped | Subtests passed |
|---|---|---|---|---|---|
| Baseline (previous attempt, step 2, pre-migration) | 569 | 0 | 0 | 2 | 2 |
| Now (after repair) | 634 | 0 | 0 | 2 | 2 |

- **Failing test ids in the baseline:** none.
- **New failures against the baseline:** none. The previous attempt's 2 failures (`test_close_authorization_guard.py::test_principal_go_*`) and 4 errors (`test_propose_actions_step_2_7.py::*`) now pass. 634 = 628 + 2 + 4.

### Behaviour evidence

- `python3 scripts/propose_actions_handoff_scan.py --self-test` prints `PASS`. This shows the **credited capability** (M-3.35-1 deferral and handoff scan).
- `python3 scripts/propose_actions_classify.py --self-test` prints `PASS`. This covers the classifier and pairing gate that the capability relies on.
- `python3 scripts/close_gate_check.py --help` shows the **rejection path** interface. `--mode closure` (the default, CAP-PP-013-05/06) "blocks any live non-terminal gate or contradictory state". `--phase` and `--disposition` are required, and "no phase is inferred". This is usage text only: it documents the refusal path but does not exercise it. The rejection paths themselves are exercised by the passing suite, including:
  - `test_close_authorization_guard.py::test_principal_go_without_pointer_fails_check_a` (FAIL);
  - `::test_v323_voided_close_fails`;
  - `test_propose_actions_step_2_7.py::test_negative_unmet_surfaces_friction`;
  - `test_propose_actions_handoff_scan.py::test_not_a_git_repository_is_unavailable_not_clean`.

### Limitations

- **sha256 not verified here.** This seat recorded git blob ids only; it did not compute sha256 (the prompt's command set has no digest tool). The expected release sha256 prefixes above are the supervisor's figures and are not matched by this seat.
- **Staging cross-check refused.** A `git hash-object` cross-check against the supervisor's staging copies was refused by the session allowlist. Per the dispatch rules it was not retried.
- **Probes not run.** The fixture-plan close-gate probe (M-3.35-3), `wake_up.py`, and the L006 `study_topic.py` reachability check were not run. They are outside the allowed command set.
- **Stale spec pin.** `@aget-canonical-specs` in AGENTS.md still reads `v3.33.1`. AGENTS.md is protected and was not edited.
- **Not pushed.** This is a local commit only; the supervisor handles the push.

### Rollback

`git revert <this repair commit>` restores the state of `a9e801d8053b91d9f332be3a7ec01f2346c7cb4e`. The full pre-migration reference remains `cd4ef837a1da04c0c5e5b9eb3afbe993d95d5412`. Do not reset shared history.

### Terminal

**BEHAVIOUR_VERIFIED**

Reason: there are no new failures against the baseline (634 passed, 0 failed, 0 errors), and both self-tests pass. The three delivery defects from the previous attempt are resolved. The terminal is not ACCEPTED because this seat did not independently confirm the release sha256 digests.

---

## Attempt v336-b2-OpenAI-DeepResearch-aget

- Member: public-OpenAI-DeepResearch-aget
- Route: v3.36.0 kit route, batch 2, private-supervisor-AGET plan Gate 3
- Date: 2026-10-11. Version 3.35.0 → 3.36.0.
- Release pins: core `aget-framework/aget` v3.36.0 = `24de1eb0104962ef7aab39f05ccc740876d5e5f2`; `template-analyst-aget` v3.36.0 = `ca1f73f9545ee543eb2fbfd20d40ef29b1575f75` (not re-verified by this seat).
- Rollback reference (pre-migration HEAD): `e210251d097dfc508b9deb3c24a0a42cc14c7135`.

### Step-3 paths

Unprotected payload was placed as release bytes by the approved write list before this session; this session recorded blob ids only.

| Path | Action | Git blob after |
|---|---|---|
| `.aget/specs/skills/SKILL-045_aget-ask.yaml` | placed (not edited here) | `4b57926eb558a41320ea07d6edf2799153a1999a` |
| `LICENSE` | placed (new) | `4b237bd067d2ab3308fa470ddbf545632adc4c9b` |
| `knowledge/patterns/README.md` | placed | `e5aa24ce19f93678f7228a144732f9c728ceff45` |
| `ontology/ONTOLOGY_analyst.yaml` | placed | `60bb8d2b0350bda4b90c937b201dbfaf79c3e11c` |
| `planning/skill-proposals/INDEX.md` | placed | `45155a0f3b8adde73c2ca6caf4d1fa3c24efbee0` |
| `scripts/check_initiatives.py` | placed | `91dde7935a43b49e575eb97f624d286160e9d269` |
| `scripts/close_gate_check.py` | placed | `c246babc4475494230fbcee1c9e3ced1b47ac11c` |
| `scripts/propose_actions_classify.py` | placed | `6023b61bf6d19f5d52d217582d0d1a80d5a18207` |
| `scripts/propose_actions_handoff_scan.py` | placed | `c2fb3014126ca8ad2508f2d95399d9d73b0ed34d` |
| `scripts/record_goals_ext.py` | placed | `5684cd21d081f310068c3a0e1b62eb56be3f9e5e` |
| `scripts/study_topic.py` | MERGE (release change applied with Edit) | `fe09f37016021982087ef2761a0e7223174c0051` (from `git diff --cached --raw --no-abbrev`) |
| `specs/AGET_PROJECT_PLAN_SPEC.md` | placed | `b5399e43e206420e905e016017500135cf083c02` |
| `specs/CLI_SUBSYSTEM_SPEC.md` | placed | `d3ce31442bf0fe54a3e8c70ba75b7ceb29501bbf` |
| `specs/CLI_VOCABULARY.md` | placed | `68fa7c556e5cc4e94e713d8ad4ca2dbc11edcdd9` |
| `tests/test_close_authorization_guard.py` | placed | `800771249fee6f6f365050aa8c2d38d894c09bc6` |
| `tests/test_propose_actions_handoff_scan.py` | placed | `21210825ba1d2ad178292a497ecfe0221881b39c` |
| `tests/test_propose_actions_outcome_gating.py` | placed | `8107464ca6fb4c57e49b59080e8c370e1b1f0aec` |
| `.claude/skills/aget-expand-ontology/SKILL.md` | KEEP (own copy; release bytes not taken) | not recorded (see Limitations) |

Step-4 carriers:
- `.aget/version.json`: `aget_version` 3.35.0 → 3.36.0. One `migration_history` entry appended in the form of the preceding 3.35.0 entry (an object): version 3.36.0, from 3.35.0, date 2026-10-11, the route above, attempt `v336-b2-OpenAI-DeepResearch-aget`.
- `manifest.yaml`: line 3 `version: 3.35.0` → `version: 3.36.0`. Nothing else.
- `handoffs/FLEET_MIGRATION_CONTRACT_v3.30.0.json`, row CI-3000-01, `scripts/study_topic.py` entry: `sha256_current` set to `76b8549dcac10ab1dd1277175842752a35eff4ff6bc4ce37f362c2c31f7fd172`; `sha256_at_v3.30.0` unchanged; the specified sentence appended to `amended_post_tag`. No other change.

### Protected files (written by the principal, not edited here)

`.claude/skills/aget-check-evolution`, `aget-check-kb`, `aget-check-sessions`, `aget-close-project`, `aget-create-goal`, `aget-create-project`, `aget-create-skill`, `aget-enhance-health`, `aget-enhance-spec`, `aget-file-issue`, `aget-propose-goals`, `aget-propose-initiative`, `aget-propose-skill`, `aget-record-lesson`, `aget-review-project`, `aget-save-state` (each `SKILL.md`), and `AGENTS.md` (reads `@aget-version: 3.36.0`).

`.claude/skills/aget-propose-initiative/SKILL.md` is not tracked by this repository's git (ignore rules, left unchanged). It is therefore not staged, and a push will not carry it.

### Tests

| | Passed | Failed | Errors | Deselected | Subtests passed |
|---|---|---|---|---|---|
| Before (baseline.json, HEAD e210251) | 634 | 0 | 0 | 2 | 2 |
| After (step 5, same command) | 634 | 0 | 0 | 2 | 2 |

- Failing ids before: none. Failing ids after: none. Counts are identical. The suite includes the contract digest check for `scripts/study_topic.py`, which passes against the re-pinned value.

### Behaviour evidence (step 5)

- `python3 scripts/propose_actions_handoff_scan.py --self-test` printed `PASS`. This shows the **credited capability** (the handoff scan).
- `python3 scripts/propose_actions_classify.py --self-test` printed `PASS`. This covers the classifier the capability relies on.
- `python3 scripts/close_gate_check.py --help` printed usage only. It documents the **rejection path** interface (closure mode blocks live gates; `--phase` and `--disposition` are required) but does not exercise it. No command in this session ran a live rejection; the suite's rejection tests passed (634 passed).

### Preservation

- `scripts/study_topic.py`: the release differs from this seat's copy only in the receiver-owned `_resolve_canonical_spec_roots` region (explicit-declaration early return, `study_topic.canonical_root` config support, bounded `aget-framework/aget` portfolio layout; 32 diff lines against the 25 the prompt cited) and in the one release change, which was applied: the gh#2777 `total == 0 and suppressed` branch in `generate_report`. After the edit, `git diff --no-index` against the release shows only the receiver-owned region. Every receiver line is kept.
- `.claude/skills/aget-expand-ontology/SKILL.md`: kept untouched; `git status` shows it unmodified relative to HEAD.
- No other path was touched.

### Limitations

- The sha256 of the kept `aget-expand-ontology/SKILL.md` was not computed (no digest tool in the allowed command set), and a `git hash-object` on that path was refused. Its difference from release sha256 `624d82a238de48ff896a92b21ef497ab02a23ed17297c778bfaa85e5cb930282` is therefore not recorded here. It is unchanged from HEAD.
- Release sha256 digests were not independently verified; blob ids only. Release tags were not verified by this seat.
- `@aget-canonical-specs` in AGENTS.md is a protected file and was not edited here.
- Local commit only; not pushed.

Terminal: BEHAVIOUR_VERIFIED

---

## ODR-R001 migration-close counts (2026-11-12)

Observed clock: `Thu Nov 12 00:29:14 PST 2026` (`date`). This supplement
records local evidence and held work; it does not revise either attempt's terminal.

### Reachability counts

| Topic | Authorized command | Artifact count | Disposition |
|---|---|---|---|
| `v3.35.0` | `python3 scripts/study_topic.py --topic v3.35.0` | Not measured | ACCOUNTED-NOT-MET: command skipped under the read holds described below. |
| `v3.36.0` | `python3 scripts/study_topic.py --topic v3.36.0` | Not measured | ACCOUNTED-NOT-MET: command skipped under the read holds described below. |

Source inspection establishes the conflict before execution:

- `scripts/study_topic.py:1669` and `:1670` resolve canonical sources before
  argument processing; `_resolve_canonical_spec_roots` (`:1023`) can resolve
  outside this copy and discover sibling checkouts.
- `scripts/study_topic.py:1749` unconditionally invokes `find_inbox`; that
  function (`:1354`) recursively searches `inbox/` and reads recent Markdown
  items. The available arguments (`:1684`–`:1707`) provide no option to exclude
  that surface or require all reads to stay in this copy.

Neither study command was started: this run forbids repository-wide inbox reads
and reads of sources outside the named scope in this copy. No altered search,
substitute counter, or inferred count is presented as the requested result.
**Not measured is not zero.** The conditional L008 lesson and
`.aget/evolution/index.json` update were therefore not triggered; neither file
was created or edited for this job. A subsequent count of at least one remains
unverified for both topics.

Deferred: the two reachability measurements and, only if either measurement is
zero, the L008 lesson/index repair and repeat measurement. Cause: the search's
mandatory read surfaces conflict with this run's holds. Control: a later owner
session operating under its own authorized read scope; this run does not lift a
hold or authorize a script change. Re-check when that scope permits the commands,
before treating migration reachability as closed.

### Local-refs-only trunk count and authorized divergence

Command: `git rev-list --left-right --count origin/main...main`.
Observed before this run's first commit: **`0 0`** (left: `origin/main`-only;
right: `main`-only). Base HEAD:
`e065cf93420b7efe466f0da3748443600336a712`.

No fetch was run. This compares existing local refs only; it establishes neither
remote freshness nor remote landing. The run's subsequent commits are local-only
by authorization. Any resulting ahead count is authorized divergence under the
receipt's existing separate-push arrangement and this run's no-push hold. The
lift condition is a separately authorized owner/supervisory push and subsequent
parity measurement; that actor controls it. Re-check before asserting remote
landing or closing trunk parity. This run does not perform that push.

## ODR-R001 local SHA-256 comparisons (2026-11-12)

Observed clock: `Thu Nov 12 00:30:26 PST 2026` (`date`). Command:

```text
shasum -a 256 scripts/close_authorization_guard.py tests/test_propose_actions_classify_hardening.py tests/fixtures/l980_session_2026_05_21_action_batch.json .claude/skills/aget-expand-ontology/SKILL.md
```

| Local path | Local SHA-256 | Recorded comparator | Result |
|---|---|---|---|
| `scripts/close_authorization_guard.py` | `8bc4f5f9d1b560df11004e8fa3a6ff574832ab9db23b2b233896fe92deffc156` | `8bc4f5f9d1b5` — repair table, expected release prefix | **MATCH** against the recorded 12-character prefix only. |
| `tests/test_propose_actions_classify_hardening.py` | `132e931f25ea344d1112eec3b17055f76ec80c1b59b3fda7badd079e132baa7e` | `132e931f25ea` — repair table, expected release prefix | **MATCH** against the recorded 12-character prefix only. |
| `tests/fixtures/l980_session_2026_05_21_action_batch.json` | `f325660825f5728ac03d4d30ca8f1ff40976515de9ac17f48bb0618d125bf243` | `f325660825f5` — repair table, expected release prefix | **MATCH** against the recorded 12-character prefix only. |
| `.claude/skills/aget-expand-ontology/SKILL.md` | `693129a6257a3e4095c213aae9aaf920340b51f7d60388cc7e47c0ae6e4cbe48` | `624d82a238de48ff896a92b21ef497ab02a23ed17297c778bfaa85e5cb930282` — v3.36 attempt, Limitations | **MISMATCH** against the recorded full release digest. |

**Digest-list objective: MET.** All four local digests and comparisons are now
recorded. For the three repair files, the receipt supplies prefixes rather than
full expected digests; a prefix match does not establish full release-digest
identity. No external source or release tag was consulted.

The ontology skill's mismatch is consistent with the v3.36 attempt's explicit
**KEEP** disposition (own copy; release bytes not taken). It is recorded as a
content difference, without attributing when or why the local bytes were authored.
The skill was not edited. No probe, fixture execution, wake-up script, or test was
started, and no behaviour claim or terminal-state change follows from these hashes.

Local-refs-only parity re-read after the counts commit `d022f79` and before this
section's commit: **`0 1`**. No fetch was run. The one local-only commit is the
authorized divergence described in the counts supplement; its lift condition,
controlling actor, and re-check point remain the same.

## v3.36 close addendum

Run: **ODR-R002**. Observed clock: `2026-11-12T00:41:05-0800 PST`
(`date`), followed by the local digest and local-ref commands below. This
addendum supplies the missing local SHA-256 evidence for all 18 paths in the
v3.36 Step-3 table. It preserves the attempt's **BEHAVIOUR_VERIFIED** terminal.

### Local SHA-256 inventory

Command: `shasum -a 256` over exactly the 18 listed paths. These are the current
local bytes; no release checkout, tag, external source, or network was consulted.

| Path | Local SHA-256 |
|---|---|
| `.aget/specs/skills/SKILL-045_aget-ask.yaml` | `6135a652016dd9667f6f8579de10fb4f024592d5585d6fa4b09b3e53fc49bea3` |
| `LICENSE` | `908f7a56742c1f31c758142487d313aeb284143eb59b4bfe37f7ef150704d3bf` |
| `knowledge/patterns/README.md` | `766063d922dd885d2c2147f5c35ec6616206cf3fca10f9257e00a67cc807e81d` |
| `ontology/ONTOLOGY_analyst.yaml` | `f3806714bfca6ee45d9635e9b45b3c88675aff30abfe45c3c630102af7d4810e` |
| `planning/skill-proposals/INDEX.md` | `71dc60156b8cc6b8a8130559b54d7d9fd34ef8b799377e5593c16cdea4a279fc` |
| `scripts/check_initiatives.py` | `e0479252540218bc5d06954aece8ae635203a9b7412c59a14e71d544e0ddb450` |
| `scripts/close_gate_check.py` | `0535097672016ed17a0def17cbca15a18f3a2108fb69982b4015ec4e89acffda` |
| `scripts/propose_actions_classify.py` | `e9b8c13bac104d624a758e3a9ca470e2559f4a6452e095b7c6d0643fae466a06` |
| `scripts/propose_actions_handoff_scan.py` | `f23e7ed90522da065570316da31c90d88f704bc721278034414484c6b17dbfa2` |
| `scripts/record_goals_ext.py` | `dcf43ad8af4fbb5874b690c93f2669ff7bb308586d47766a8b85d7a9a376e4ca` |
| `scripts/study_topic.py` | `76b8549dcac10ab1dd1277175842752a35eff4ff6bc4ce37f362c2c31f7fd172` |
| `specs/AGET_PROJECT_PLAN_SPEC.md` | `72a15d2e77f0aaa12e82cf55983bce9942cce01a474524abcc851d6a9ea18c7b` |
| `specs/CLI_SUBSYSTEM_SPEC.md` | `66c339826f466940277354a2f534d10957b3241f452238c4590808fd1d9a61e4` |
| `specs/CLI_VOCABULARY.md` | `f70282c2fbc5e136c7773b450cc4297c9c7626a465a727710d39b2dca79e025c` |
| `tests/test_close_authorization_guard.py` | `4cf231c7f5fd82f792f557b51de4ae504477bee959f31c7d9a3d7089c86e5e3e` |
| `tests/test_propose_actions_handoff_scan.py` | `bfb36a8433c41908592354569365f103580c09824de7e7a1ec3dbc70029c1777` |
| `tests/test_propose_actions_outcome_gating.py` | `06ece11958e199d672f868764cbdf1e5e25eb8e2547f2110db4251d4eb2fcafa` |
| `.claude/skills/aget-expand-ontology/SKILL.md` | `693129a6257a3e4095c213aae9aaf920340b51f7d60388cc7e47c0ae6e4cbe48` |

### Kept skill: local versus recorded release figure

| Kept path | Local SHA-256 | Release SHA-256 recorded in v3.36 Limitations | Comparison |
|---|---|---|---|
| `.claude/skills/aget-expand-ontology/SKILL.md` | `693129a6257a3e4095c213aae9aaf920340b51f7d60388cc7e47c0ae6e4cbe48` | `624d82a238de48ff896a92b21ef497ab02a23ed17297c778bfaa85e5cb930282` | **DIFFER** |

The difference is consistent with the recorded **KEEP** disposition. It does not
identify the author or date of the local content. The skill was not edited. The
release figure is the receipt's comparator, not an independently verified release
hash. No full release-identity claim follows for the other 17 paths.

### Local-refs-only trunk count and authorized divergence

Command: `git rev-list --left-right --count origin/main...main`.
Observed after the lesson/index commit `ad257a9` and before this addendum's
commit: **`0 4`** (left: `origin/main`-only; right: `main`-only).

No fetch was run. This compares existing local refs and establishes neither
remote freshness nor remote landing. The four local-only commits, and this
run's subsequent addendum and record commits, remain authorized local divergence
under the receipt's separate-push arrangement and this run's no-push hold.
**Lift condition:** a separately authorized supervisor push and a subsequent
parity measurement. **Controller:** the supervisor. **Re-check:** during the
later owner/supervisor review, before asserting remote landing or migration close.
This run does not authorize or perform that outward action.

### Reachability and remaining holds

The new Framework lesson
`.aget/evolution/L008_v335_v336_migration_reachability.md` and its index entry
were committed as `ad257a9`; `.aget/evolution/index.json` now has `next_id: 9`.
The lesson names v3.35.0, v3.36.0, their three migration commits, and this receipt.
Both reachability counts remain **Not measured**. The attended owner session
controls the deferred measurement; re-check when that session authorizes the
search's actual read scope, before claiming measured reachability.

Skipped under holds: `scripts/study_topic.py`, all probes and tests, release/tag
verification, fetch, push, issue filing, and edits to protected files. No new
behaviour or acceptance claim is made by this addendum.

## Attempt v339-b339d-OpenAI-DeepResearch-aget

| Field | Value |
|---|---|
| Member | `public-OpenAI-DeepResearch-aget` |
| Route | SOP_fleet_migration v1.11.0 Part B at v3.39.0, batch 339d (second-wave group, local-only install, no push) |
| Date | 2026-12-09 |
| Operator | headless session launched by `private-supervisor-AGET` on the principal's authorization |
| Version | 3.38.0 → 3.39.0 |
| Pre-migration HEAD (rollback reference) | `8579500cf4dd6656f4335addcd9f8dee52b4c039` |

### Release pins

| Surface | Tag | Peeled commit |
|---|---|---|
| core `aget-framework/aget` | v3.39.0 | `add600f99de47087d795a0c1351ce12ef16133f2` |
| `template-analyst-aget` | v3.39.0 | `a808f75a63ebf9905613a0d24847bd40dfb84e0d` |

This session did not verify the tags itself; the pins are the supervisor's. Release documents read: `RELEASE_HANDOFF_v3.39.0.md`, `REMOTE_MIGRATION_MESSAGE_v3.39.0.md`, `DEPLOYMENT_SPEC_v3.39.0.yaml` from the batch packet stage.

### Step-3 paths

Blob id column: `git hash-object <path>` after the change. The three PLACED paths were hashed with the exact commands the dispatch shows. `git hash-object` on the merged paths was refused by the session allowlist; under the dispatch rules a refused call is final, so no other way was tried and those ids are **not recorded** here (they are fixed by this attempt's commit).

| Path | Action | Blob id after |
|---|---|---|
| `.aget/context/relationships.yaml` | MERGE (version stamp only) | not recorded (hash-object refused) |
| `.aget/context/scope.yaml` | MERGE (version stamp only) | not recorded (hash-object refused) |
| `.aget/identity.json` | MERGE (version field only) | not recorded (hash-object refused) |
| `.aget/persona/archetype.yaml` | MERGE (version stamp only) | not recorded (hash-object refused) |
| `.aget/persona/style.yaml` | MERGE (version stamp only) | not recorded (hash-object refused) |
| `.aget/reasoning/decision_authority.yaml` | MERGE (version stamp only) | not recorded (hash-object refused) |
| `.aget/reasoning/planning_patterns.yaml` | MERGE (version stamp only) | not recorded (hash-object refused) |
| `.aget/skills/capabilities.yaml` | MERGE (version stamp only) | not recorded (hash-object refused) |
| `.aget/skills/phase_mapping.yaml` | PLACED (release bytes, not edited) | `3170b2bf1101538ce8abf121d1e4d3530425f797` |
| `.gitignore` | MERGE (2 release lines added) | not recorded (hash-object refused) |
| `scripts/capture_friction.py` | PLACED (release bytes, not edited) | `606a2df47ce7ee20c49139bcdea56a597c161af1` |
| `scripts/friction_review_ext.py` | PLACED (release bytes, not edited) | `8b36755a2104185c964dd3f218e38df5dc827387` |
| `.claude/settings.json` | MERGE (no release text; file unchanged) | not recorded (hash-object refused); unchanged from `8579500` |

Step-4 carriers: `.aget/version.json` `aget_version` 3.38.0 → 3.39.0 and one `migration_history` object appended in the form of the existing v3.35–v3.38 objects; `manifest.yaml` top-level `version` 3.38.0 → 3.39.0 (its trailing comment kept).

### Protected files

`.claude/skills/aget-record-friction/SKILL.md` and `AGENTS.md` were written by the principal for this release. They were read, not edited, in this session and are staged in this attempt's commit. `AGENTS.md` reads `@aget-version: 3.39.0`; its `@aget-canonical-specs` pin (v3.36.0) is unchanged, as the migration message expects.

### Tests

| Run | Command | Result | Failing ids |
|---|---|---|---|
| Before (baseline.json, HEAD `8579500`) | `python3 -m pytest -q -rfE -p no:cacheprovider` | 672 passed, 2 skipped, 2 subtests passed | none |
| After (this session, last pytest run) | `python3 -m pytest -q -p no:cacheprovider` | 672 passed, 2 skipped, 2 subtests passed | none |

Same counts, no failures before or after: no new failure.

### Behaviour evidence (step 5)

| Command | Output | Shows |
|---|---|---|
| `python3 scripts/propose_actions_handoff_scan.py --self-test` | `PASS` | **Credited capability**: the built-in cases find an untracked handoff in `planning/` for a candidate subject (MATCHED) and classify an old committed handoff, an unmatched subject and a non-repository correctly. |
| `python3 scripts/propose_actions_classify.py --self-test` | `PASS` | **Rejection path**: its cases require UNMET for a synthesis batch with its audit removed and for a gated outcome step not listed as a decision, and UNAVAILABLE for an undeclared focus; all were rejected as expected. |
| `python3 scripts/close_gate_check.py --help` | usage text, exit 0 | The script loads and documents its closure mode that blocks a live non-terminal gate; `--help` exercises neither the capability nor the rejection. |

### Preservation

- Eight `.aget/` merges: base → release changed only the `# Version:` header (`"version"` field in `identity.json`). Each local copy took `3.39.0` in that one line; every other local line (6, 6, 3, 6, 5, 11, 9, 9 own lines respectively, comments included) stays as it was. No base line was removed by the release.
- `.gitignore`: the release added `# the capture hook wiring is versioned (v3.39.0)` and `!.claude/settings.json` after its `.claude/settings.json` ignore line. This copy has no such ignore line, so both release lines were added near the top, after the AGET block, where the release places them; all six own lines and the rest of the file are kept.
- `.claude/settings.json`: no release text was supplied for this path, so both own lines and the whole file were kept unchanged. It already wires one `UserPromptSubmit` command (`python3 scripts/capture_friction.py`); no second capture handler was added (M-3.39-2: one hook only).
- `sessions/FRICTION_LEDGER.md` (legacy ledger) was not touched.

### Limitations

- The release's behavioural smoke (capture, repeated capture, harness-wired prompt, triage, two reviews) was **not run**: it needs an independent copy of the member and commands outside this session's allowlist. The delivered capture and review scripts were not executed here.
- The existing hook command uses a relative path (`python3 scripts/capture_friction.py`), not the release's `python3 "$CLAUDE_PROJECT_DIR/scripts/capture_friction.py"`. It now runs the S1 script because the placed file replaced the old one, but it depends on the working directory. Changing it is a protected-file step for the attended owner.
- `sessions/FRICTION_LEDGER.md` exists; if it has `## FRICTION ` rows, the fleet review reads this member INCOMPLETE until each row has an owner-reviewed locator. Copy it aside before any checkout replacement.
- Blob ids for the merged paths were not recorded (refused). Release tags were not verified by this session. Nothing was pushed; the trunk-parity count was not measured.
- Reachability V-test (`study_topic.py --topic "v3.39.0"`) was not run (scripts other than the validation commands were out of scope).

Rollback reference: `8579500cf4dd6656f4335addcd9f8dee52b4c039` (revert this attempt's commit with `git revert`; never reset shared history).

Terminal: BEHAVIOUR_VERIFIED

## Attempt v339-b33911d-OpenAI-DeepResearch-aget

| Field | Value |
|---|---|
| Member | `public-OpenAI-DeepResearch-aget` |
| Route | v3.39.1 Wave 2 batch 33911d (SUP-R170) |
| Date | 2026-12-20 |
| Operator | headless session launched by `private-supervisor-AGET` on the principal's authorization |
| Version | 3.39.0 → 3.39.1 |
| Pre-migration HEAD (rollback reference) | `994d55d69db9c57aa99c6b5375a2574ed1a0365e` |

### Release pins

| Surface | Tag | Peeled commit |
|---|---|---|
| core `aget-framework/aget` | v3.39.1 | `59eb9c963466cf92a68655ad5f68048a6ea5e446` |
| `template-analyst-aget` | v3.39.1 | `cfb6de407c97f81cb6e8ec4bb99a51080d5e5eb4` |

The pins are the supervisor's; this session did not verify the tags. The release documents named in the dispatch (`RELEASE_HANDOFF_v3.39.1.md`, `REMOTE_MIGRATION_MESSAGE_v3.39.1.md`, `DEPLOYMENT_SPEC_v3.39.1.yaml`) were not opened in this session; the work followed the dispatch's own step list.

### Step-3 paths

Blob ids come from `git hash-object <path>` after the change. `git hash-object` is not permitted for merged files, so those ids are not recorded.

| Path | Action | Blob id after |
|---|---|---|
| `.aget/context/relationships.yaml` | MERGE (`# Version: 3.39.1`) | not recorded: git hash-object is not permitted for merged files |
| `.aget/context/scope.yaml` | MERGE (`# Version: 3.39.1`) | not recorded: git hash-object is not permitted for merged files |
| `.aget/identity.json` | MERGE (`"version": "3.39.1"`) | not recorded: git hash-object is not permitted for merged files |
| `.aget/persona/archetype.yaml` | MERGE (`# Version: 3.39.1`) | not recorded: git hash-object is not permitted for merged files |
| `.aget/persona/style.yaml` | MERGE (`# Version: 3.39.1`) | not recorded: git hash-object is not permitted for merged files |
| `.aget/reasoning/decision_authority.yaml` | MERGE (`# Version: 3.39.1`) | not recorded: git hash-object is not permitted for merged files |
| `.aget/reasoning/planning_patterns.yaml` | MERGE (`# Version: 3.39.1`) | not recorded: git hash-object is not permitted for merged files |
| `.aget/skills/capabilities.yaml` | MERGE (`# Version: 3.39.1`) | not recorded: git hash-object is not permitted for merged files |
| `.aget/skills/phase_mapping.yaml` | PLACED (release bytes, not edited) | `8e639cc9729d476374a718cd5faeca4508b68d02` |
| `scripts/capture_friction.py` | PLACED (release bytes, not edited) | `93bf3000fc319eaa77de6c30b4cd5d554fe1b437` |
| `scripts/friction_review_ext.py` | PLACED (release bytes, not edited) | `25c1342027626c4d12e5a5faf7bcf426bff1f16e` |
| `scripts/wind_down.py` | PLACED (release bytes, not edited) | `8221e7a17046aef53c468210f958a7a0eed5f93b` |
| `tests/_friction_capture_fixture.py` | PLACED (new, release bytes) | `af6664258a60c17729d35bf15cda07cc5e0cd0b6` |
| `tests/test_friction_capture_event_id.py` | PLACED (new, release bytes) | `3654eeaedb90626e9b475441bb6cee3d59bb76bc` |
| `tests/test_friction_capture_recovery_mark.py` | PLACED (new, release bytes) | `7d1d201904b1b19a84f537ce3cbe71985ca69c0b` |
| `tests/test_friction_review_weak_hash_b324.py` | PLACED (new, release bytes) | `312c23e9a1a6763481db8083b51813965329d5dc` |
| `tests/test_wind_down_same_minute.py` | PLACED (new, release bytes) | `14db05af3f1b71aa65e8dac6ba51aef0ada0e741` |

Step-4 carriers: `.aget/version.json` `aget_version` 3.39.0 → 3.39.1, and one `migration_history` object appended in the form of the preceding entries (version 3.39.1, from 3.39.0, date 2026-12-20, route `v3.39.1 Wave 2 batch 33911d (SUP-R170)`, attempt `v339-b33911d-OpenAI-DeepResearch-aget`). `manifest.yaml` top-level `version` 3.39.0 → 3.39.1, trailing comment kept.

### Protected files

`AGENTS.md` was written by the principal (reads `@aget-version: 3.39.1`). It was read, not edited, and is staged unedited.

### Tests

| Run | Command | Result | Failing ids |
|---|---|---|---|
| Before (baseline.json, HEAD `994d55d`) | `python3 -m pytest -q -rfE -p no:cacheprovider` | 672 passed, 2 skipped, 2 subtests passed | none |
| After (this session, last pytest run) | `python3 -m pytest -q -p no:cacheprovider` | 707 passed, 2 skipped, 2 subtests passed | none |

No failure before or after. The 35 extra passes are the five placed test files.

### Behaviour evidence (step 5)

| Command | Output | Shows |
|---|---|---|
| `python3 scripts/propose_actions_handoff_scan.py --self-test` | `PASS` | **Credited capability**: the handoff scan's built-in cases classify untracked, committed, unmatched and non-repository inputs as expected. |
| `python3 scripts/propose_actions_classify.py --self-test` | `PASS` | **Rejection path**: its cases require UNMET or UNAVAILABLE for batches that fail the gate, and those were rejected as expected. |
| `python3 scripts/close_gate_check.py --help` | usage text, exit 0 | The script loads and documents its closure mode; `--help` exercises neither the capability nor a rejection. |

The placed friction and wind-down tests (same-minute wind-down, capture event id, recovery mark, weak-hash review) pass inside the full suite.

### Preservation

- Eight `.aget/` merges: only the release's version line (`# Version:` header, or the `"version"` field in `identity.json`) changed from 3.39.0 to 3.39.1. Every other local line (6, 6, 3, 6, 5, 11, 9, 9 own lines respectively, comments included) is kept. The release's single changed line was present in each merged file.
- No other path was touched. `sessions/friction_captures.md` is already ignored by this repository's `.gitignore` (rule added in commit `9306a54`) and is not tracked. This repository is public on GitHub and that file holds verbatim notes, so it was not staged, force-added, committed or pushed. `.gitignore` was not edited.

### Limitations

- Release tags were not verified by this session. The release documents were not opened.
- Blob ids for the eight merged paths are not recorded (not permitted).
- The release's behavioural smoke for capture and wind-down was not run beyond the suite and the three validation commands.
- Reachability V-test (`study_topic.py --topic "v3.39.1"`) and trunk-parity were not run. Nothing was pushed.

Rollback reference: `994d55d69db9c57aa99c6b5375a2574ed1a0365e` (revert this attempt's commit with `git revert`; never reset shared history).

Terminal: BEHAVIOUR_VERIFIED
