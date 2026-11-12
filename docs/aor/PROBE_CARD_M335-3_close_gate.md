# NOT EXECUTED: M-3.35-3 close-gate probe card

Run: ODR-R004. Static source review only. Observed clock: `2026-11-12 01:16:52 PST -0800` (`date`). No script, test, help command, probe, or fixture was executed or created for this card.

## Why this remains a probe card

`docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md:82` says the original dispatch forbade scripts and the temporary-file redirect needed for the fixture plan. The repair receipt at `:154` records help text only, explicitly distinguishing it from exercising the refusal; `:164` again records the fixture-plan probe as outside that attempt's command set. This run also holds script execution. The card prepares a later measurement; it does not change either receipt's result or establish runtime behaviour.

## Refusal path in this copy

The interface declares closure as the default mode (`scripts/close_gate_check.py:862-865`):

```python
p.add_argument('--mode', choices=('closure', 'audit'), default='closure',
               help="closure (default, CAP-PP-013-05/06) blocks any live non-terminal "
                    "gate or contradictory state; audit (CAP-PP-013-08) reports stale "
                    "stamps under a legitimately-terminal plan as HYGIENE")
```

Both phase and target disposition must be supplied. Omitting phase returns `E-PHASE-MISSING` (`scripts/close_gate_check.py:877-879`); omitting disposition raises `E-DISP-MISSING` in `scripts/close_gate_lifecycle.py:153-155`. A bare historical probe command would therefore risk measuring invocation error instead of gate refusal.

The proposed fixture's `## Gate 1: Live work` matches the gate-heading expression at `scripts/close_gate_check.py:204`; `Pending` matches the nonterminal expression at `:150-153`. The scanner then emits this finding (`:234-241`):

```python
status = m.group(1).strip().lstrip('*').strip()
if _NONTERMINAL_STATUS_RE.match(status) or _HOURGLASS_RE.search(status):
    if gid is not None and gid in exempt:
        in_gate = False       # validly superseded; not a live gate
        continue
    violations.append(('gate_heading_nonterminal',
                       f"{heading} -> {status[:40]}"))
    in_gate = False          # counted; stop scanning this section
```

The main path resolves supersession before adding that scanner's findings (`scripts/close_gate_check.py:920-926`). This fixture declares no supersession. The finding maps to CAP-PP-013-06 (`scripts/close_gate_lifecycle.py:32-36`), whose lifecycle class is pre-close-verifiable (`specs/AGET_PROJECT_PLAN_SPEC.md:1064`). Its semantic class is substantive work (`:1090`). Entry partitioning blocks it for `Complete` (`scripts/close_gate_lifecycle.py:232-244`):

```python
elif f.semantic_class == "substantive_work":
    (blocking if disposition == "Complete" else carried).append(f)
```

Closure entry also checks lawful transitions (`scripts/close_gate_check.py:943-948`). `In Progress` to `Complete` is lawful (`specs/AGET_PROJECT_PLAN_SPEC.md:1122`), so the planned refusal isolates the live gate rather than an invalid source-state transition. Main calls entry partitioning at `scripts/close_gate_check.py:988-989` and derives refusal at `:1025-1027`:

```python
exit_code = 3 if document_error else (2 if transition_block or blocking or accounting["unaccounted"]
                                       or accounting["orphan"]
                                       or accounting["nonwaivable"] else 0)
```

The blocking branch prints the verdict at `scripts/close_gate_check.py:1100-1105` and returns `2` at `:1120`. Audit-only downgrading is conditional on audit plus exit (`:1012-1023`); it is not taken by this closure-entry command. This card covers the live-gate refusal for a `Complete` target, not every mode, phase, or reasoned disposition.

## Exact future fixture and command

A later authorized owner session would create a disposable local Markdown file at `docs/aor/ODR-R004/fixture_M335-3_close_gate.md` with exactly these bytes, including a final newline:

```markdown
# M335-3 nonterminal close fixture
**Plan_Status**: In Progress

## Gate 1: Live work
**Status**: Pending
```

This is a synthetic input, not a governed project plan or an instruction to create one. Keep it outside any commit. It needs neither an unfinished-work JSON file nor `--write-unfinished-json`.

Run from this copy's root, only under a later authorization:

```text
python3 scripts/close_gate_check.py --mode closure --phase entry --disposition Complete --quiet docs/aor/ODR-R004/fixture_M335-3_close_gate.md
```

Static prediction of standard output, not captured execution output:

```text
close-gate: BLOCK — 1 decision reason(s) in fixture_M335-3_close_gate.md [mode=closure phase=entry disposition=Complete]:
```

Expected process exit: **2**. Expected stderr: empty. Quiet mode suppresses the finding-detail and advisory lines (`scripts/close_gate_check.py:830-835`, `:1108-1119`), while the BLOCK verdict remains unconditional. The underlying single finding should be `gate_heading_nonterminal`, detail `Gate 1: Live work -> Pending`.

Prediction prerequisites: the inspected source and companion lifecycle module remain unchanged; the default local spec is used; its schema loads successfully; and the fixture is readable. The companion's `AGET_PROJECT_PLAN_SPEC` environment override can select another spec (`scripts/close_gate_lifecycle.py:22-24`); no environment value was inspected here. A later operator must establish the local-spec precondition before interpreting the result. The fixture's document identity does not match the release-completion predicate (`scripts/close_gate_lifecycle.py:427-432`), so it does not request the optional release-guard subprocess (`scripts/close_gate_check.py:954-959`).

## Temporary-file need and disposition

The earlier run needed a real fixture file on disk, usually supplied through a temporary-file redirect: the checker requires `is_file()` and reads UTF-8 contents (`scripts/close_gate_check.py:889-896`). Merely printing fixture text or reading `--help` cannot exercise this refusal. Receipt `:82` identifies both script execution and that redirect as forbidden; receipt `:164` preserves the later non-execution. Those historical restrictions are the documented cause, not a claim that today's shell cannot write a file.

Deferred: create the disposable fixture, execute the exact command, capture stdout/stderr and the true process exit, then remove the fixture under that session's authorized commands. Controller: the owner Aget's later session. Unblock condition: explicit execution and fixture-file authorization within an acceptable read scope. Re-check when the owner reviews this card, before claiming M-3.35-3 was exercised. No approval is requested or presumed by this run.
