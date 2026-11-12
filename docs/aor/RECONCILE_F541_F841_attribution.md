# F541/F841 attribution reconciliation — static, NOT EXECUTED

Banner: RUN · F541/F841 attribution reconciliation, CF-08 disposition record  
Run: ODR-R007; engine: codex.  
Observed clock: `Thu Nov 12 02:03:49 PST 2026` (`date`).

## Disposition

**Resolved-by-static-read:** the F541/F841 / `--no-verify` citation is in the
v3.27.0 → v3.28.0 `migration_history` entry of `.aget/version.json`, not in the
body of commit `6374cb4d55b5e67d0ed4be17c732cac372632a2d`.

**Lint state: Not measured.** Finding the actual citation resolves its source
attribution. It does not recover historical diagnostic locations, establish
that either diagnostic occurred, or establish whether a hook was bypassed.
No linter, payload script, probe, check, or test was run.

## Primary evidence

Exact text of `.aget/version.json:375`:

```json
        "Committed with --no-verify per published precedence: payload carries F541/F841 and hash BLOCKER wins (gh#2041)",
```

This line is a member of the `changes` array in the `migration_history` entry
whose `from_version` is `3.27.0`, `to_version` is `3.28.0`, and `date` is
`2026-07-29` (`.aget/version.json:360-378`). The tracker shorthand above is
retained solely as part of the exact quotation; no tracker was queried.

The complete local message was read with:

```text
git show --no-patch --format='%H%n%B' 6374cb4
```

The returned OID was `6374cb4d55b5e67d0ed4be17c732cac372632a2d`; its subject was
`adopt: v3.28.0 FLEET-SCRIPT payload (Gate 3 fan-out, ruling R11)`. The full
message contains neither `F541`, `F841`, nor `--no-verify`. Its historical
verification claims were read as text only and were not re-executed.

| Secondary record | Attribution needing correction | Reconciled source |
|---|---|---|
| `.aget/evolution/L006_migration_closure_leaves_no_kb_surface.md:85` | “The v3.28 commit cites” the lint/bypass rationale | `.aget/version.json:375`, in the migration-history entry |
| `sessions/SESSION_2026-07-29_v328_health_check.md:79` | “Commit body cites” that rationale | The same migration-history entry; absent from the named commit body |
| `sessions/SESSION_2026-07-29_v328_health_check.md:277-278` | Repeats “v3.28 commit” as the source of the justification | The same source correction applies; the historical tooling limitation is not a current measurement |

The hook observations in the lesson and session note are historical reports.
No hook/configuration inventory or tooling-availability measurement was made
here. Citation reconciliation supplies no new evidence for those reports.

## Replacement wording — text only, not applied

For the corollary paragraph beginning at
`.aget/evolution/L006_migration_closure_leaves_no_kb_surface.md:85`:

```text
The v3.28 migration_history entry in .aget/version.json:375 records --no-verify
against payload F541/F841 lint; the body of commit 6374cb4 does not contain
that citation. The health-check session recorded no .git/hooks/pre-commit and
only a UserPromptSubmit hook in .claude/settings.json. Those are historical
observations, not a current hook inventory or proof that a bypass occurred.
Verify the guard exists before recording that it was bypassed. Payload
F541/F841 lint state: Not measured in the static ODR-R007 reconciliation.
```

For the table row at
`sessions/SESSION_2026-07-29_v328_health_check.md:79`:

```markdown
| 4 | The v3.28 migration_history entry in .aget/version.json:375 cites --no-verify against payload F541/F841; commit 6374cb4's body does not. This session recorded no .git/hooks/pre-commit and only a UserPromptSubmit hook; those historical observations do not establish that a bypass occurred. | **Source reconciled by static read** in docs/aor/RECONCILE_F541_F841_attribution.md. L006 corollary wording is proposed there only. Payload F541/F841 lint state: **Not measured** in ODR-R007. |
```

Lines 277-278 of that session note repeat the same attribution error and
should be read with the source correction above. Neither those lines nor the
two replacement targets were edited. The proposals do not retrospectively
change the historical session's measurements or repeat them as present facts.

## ODR-R006 deferred row 1 — closed

The first deferred act in
`docs/aor/ODR-R006/RECORD_ODR-R006.md`, “Reconcile the receipt/lesson attribution
with the named commit,” is **closed as resolved-by-static-read** by this
record. The unblock condition is met: the actual historical citation source
has been identified in `.aget/version.json:375` and distinguished from the
named commit body. ODR-R006's record and static artifact remain unchanged.

The historical citation-to-diagnostic-line mapping reported as
ACCOUNTED-NOT-MET in `docs/aor/STATIC_READ_v328_payload_F541_F841.md` remains
unavailable: the recovered citation lists diagnostic codes but no file/line
sites. No current-source example is substituted for a historical diagnostic.
Closing deferred row 1 concerns attribution reconciliation only; it does not
turn the earlier mapping objective into MET or close its separate draft-use
and push deferrals. **Lint state remains Not measured.**

## Done accounting and boundaries

| Requested item | Status | Evidence |
|---|---|---|
| Quote `.aget/version.json:375` and locate the citation in migration history, not the commit body | **MET** | Exact quotation and complete-message read above |
| Supply replacement wording for L006:85 and session line 79 as text only | **MET** | Two proposed replacement blocks; neither applied |
| Close ODR-R006 deferred row 1 as resolved-by-static-read | **MET** | Explicit bounded closure above |
| Leave lint state Not measured | **MET** | No linter or execution-derived diagnostic claim |

Only this document is written for job 1. The version carrier, lesson, session
note, receipt, carry-forward card, and skill bytes are untouched. No source
diff, network action, filing, push, or remote-parity measurement is performed.
The owner Aget's later session may review and use the proposed wording under
its own authorization; this run does not apply it.
