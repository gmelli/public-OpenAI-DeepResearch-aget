# Disposition of CF-02, CF-03, CF-04, CF-05 and CF-10 (attended session)

Date: 2026-12-21. Authority: the owner's batch GO for remediations and enhancements, typed in this
repository's own session. Base commit: `00570293a10e5387f65b45cee0fc0df02d183469`.

`docs/aor/V3371_CLOSE_CARRYFORWARD.md` carried these items forward because unattended runs could not
measure them. That card and the receipts stay unedited; this file records the outcomes.

| ID | Outcome | Evidence |
|---|---|---|
| CF-02 | **Closed, met.** v3.35.0 is reachable | `study_topic.py --topic v3.35.0` returned 2 local lessons before L009 existed: L008 (names the migration commits) and L006 |
| CF-03 | **Closed, met.** v3.36.0 is reachable | `study_topic.py --topic v3.36.0` returned the same 2 local lessons before L009 existed |
| CF-04 | **Closed, met.** The close gate refuses a live gate | Probe below: exit 2, empty stderr |
| CF-05 | **Closed, met.** `wake_up.py` runs | `wake_up.py --json` reported `valid: true` on 2026-12-21, in this session's throwaway clone and in the receiver smoke (`sessions/session_2026-12-21_v339b33911d_receiver_smoke.md`) |
| CF-10 | **Closed, met.** Local history has landed | `git ls-remote origin refs/heads/main` returned the base commit above. `dc126fb` (the initiative skill) and migration commits `a9e801d`, `e210251`, `e3850ac`, `8579500`, `56f2a51` and `5573695` are its ancestors |

## CF-04 probe

Fixture and command are exactly those in `docs/aor/PROBE_CARD_M335-3_close_gate.md`, run in a
throwaway clone. `AGET_PROJECT_PLAN_SPEC` was unset, so the local specification was used. The fixture
was then deleted and never entered this repository.

```text
close-gate: BLOCK — 1 decision reason(s) in fixture_M335-3_close_gate.md [mode=closure phase=entry disposition=Complete]:
```

The output, exit code and empty stderr match the card's static prediction. The probe covers a live
gate with a `Complete` target, not every mode, phase or disposition.

## Still open

| ID | State on 2026-12-21 | Who controls it | Re-check |
|---|---|---|---|
| CF-01 | Still blocked: `gmelli/aget-aget#2009` is open | Framework Aget | Next migration |
| CF-06, CF-07 | Not re-measured. The v3.39.1 files were compared with their release tag (see L009); v3.35.0 and v3.36.0 were not | Owner | Only if full release identity is needed for those versions |
| CF-09 | Draft reviewed, not filed. Its scope request still stands; the count problem in L009 is a separate defect | Owner approval, through `/aget-file-issue` | With the L009 draft |

CF-08 was settled earlier in `docs/aor/DISPOSITION_CF-08.md`.
