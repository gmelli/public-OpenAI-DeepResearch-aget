# static, NOT EXECUTED — v3.37.1 migration-close carry-forward card

Banner: RUN · v3.37.1 migration-close carry-forward card  
Run: ODR-R005; engine: codex.  
Observed clock: `Thu Nov 12 01:40:34 PST 2026` (`date`).

This card prepares a later owner session. It does not install v3.37.1, apply a
payload diff, execute a migration check, or change a receipt terminal. This copy's
`AGENTS.md:3-4` still declares v3.36.0. The v3.35 repair and v3.36 receipt retain
**BEHAVIOUR_VERIFIED**, with the limitations below. Historical test results in
those records are not executions by this run.

## Three Migration Close V-tests — NOT EXECUTED

The command/instruction column preserves the three rows of `AGENTS.md:293-312`.
The reachability placeholder is shown with this card's target version separately;
the payload row is an instruction in AGENTS.md, not a single shell command.

| V-test | Command / instruction from AGENTS.md | Status in this run | Later pass evidence |
|---|---|---|---|
| Reachability | `python3 scripts/study_topic.py --topic "v<version>"` — target spelling: `python3 scripts/study_topic.py --topic "v3.37.1"` | **NOT EXECUTED**; artifact count **Not measured** | At least one artifact from an authorized search of the adopted version. A measured zero requires a searched-surface lesson repair and an authorized repeat. |
| Trunk-parity | `git rev-list --left-right --count origin/main...main` | **NOT EXECUTED as a migration-close V-test**; the separately permitted no-fetch observation below is not a migration-close result | `0 0`, or a close note naming authorized divergence and its lift condition. Local-ref parity alone does not prove remote freshness or landing. |
| Executed, not just delivered | `run each payload script once` | **NOT EXECUTED**; no payload script, help invocation, smoke probe, or test run | An authorized execution of each actual migration payload script, retaining target, output and true process exit. Hash identity and process exit alone cannot substitute for work performed. |

The explicit exception for a local trunk count permits only the observation
below. No migration-close V-test is claimed passed. The future v3.37.1 payload
inventory has not been supplied or inferred; do not treat earlier receipt
inventories as that release's execution list.

## Open deferrals — carry forward, do not close by documentation

Each row retains what, why, unblock condition, controller and re-check point.
Source paths and line numbers refer to this copy. Tracker references remain at
the cited local evidence locations; no current tracker status was queried.

| ID | What remains deferred | Why / current evidence limit | Unblock condition | Controller | Re-check point | Local evidence |
|---|---|---|---|---|---|---|
| CF-01 | Adopt the v3.28 ENFORCEMENT release-gate firing guard and battery, including confirmation that seat-coupling is fixed | Last recorded blocker: a framework-release-only companion. The v3.30 re-check was missed; later scoped listings did not establish an installation. Upstream status is **Not measured: network held**, not a current OPEN claim. | Framework supplies a receiver-usable payload and confirms blocker resolution; owner separately authorizes adoption and execution | Framework Aget: correction/delivery; owner Aget: adoption decision | **v3.37.1 migration**, before crediting this capability; retain the deferral if still blocked | `.aget/evolution/L006_migration_closure_leaves_no_kb_surface.md:301-308`, `:326-329`, `:403-418` |
| CF-02 | Measure and retain v3.35.0 reachability; repair and repeat only after an actual zero | **Not measured**. Mandatory inbox reads and possible outside-copy canonical resolution exceed this run's scope. Existing L008 is candidate evidence, not a positive count. | Attended owner session authorizes the actual search scope and correct receiving-copy target | Owner Aget's attended session | At that authorized session, before declaring v3.35.0 reachability closed | `docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md:268-291`; `.aget/evolution/L008_v335_v336_migration_reachability.md:60-65`; `docs/aor/REACHABILITY_CARD_v335_v336.md` |
| CF-03 | Measure and retain v3.36.0 reachability; repair and repeat only after an actual zero | **Not measured**, for the same mandatory-read conflict; no zero or positive count is inferred | Attended owner session authorizes the actual search scope and correct receiving-copy target | Owner Aget's attended session | At that authorized session, before declaring v3.36.0 reachability closed | `docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md:286-291`, `:409-418`; `.aget/evolution/L008_v335_v336_migration_reachability.md:60-65`; `docs/aor/REACHABILITY_CARD_v335_v336.md` |
| CF-04 | Create the disposable M-3.35-3 fixture, execute the close-gate refusal probe, capture output/error/true exit, and dispose of the fixture | Earlier dispatches held scripts and the fixture write; help text did not exercise refusal. The probe card's expected BLOCK/exit 2 is a static prediction. No fixture was created here. | Explicit fixture-file and execution authorization with acceptable read scope; establish the local-spec precondition | Owner Aget's later session | When reviewing the probe card, before claiming M-3.35-3 exercised | `docs/aor/PROBE_CARD_M335-3_close_gate.md:86`; `docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md:82`, `:154-164` |
| CF-05 | Obtain the omitted `scripts/wake_up.py` smoke evidence if required for migration acceptance | The receipt records non-execution, and this run expressly holds wake-up execution. No runtime result is asserted. | Later owner session establishes relevance, authorizes the script's actual scope, and records execution or an explicit reasoned disposition | Owner Aget's later session | At receipt review / v3.37.1 close preparation, before crediting that smoke evidence | `docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md:82`, `:164` |
| CF-06 | Independently establish v3.35 release identity, including full expected digests and release pins | Repair files have local hashes matched to recorded 12-character prefixes only. Release tags were not independently verified by this seat. This does not upgrade BEHAVIOUR_VERIFIED to ACCEPTED. | Separately authorized access to authoritative full release comparators/pins and comparison against the intended local files | Owner Aget's later session; release authority supplies comparator evidence | When reviewing the v3.35 repair receipt, before any full release-identity or acceptance claim | `docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md`, repair Limitations/Terminal and ODR-R001 local SHA-256 comparisons |
| CF-07 | Independently establish v3.36 release identity for the release-taken payload and release pins | All 18 local digests are now recorded, but they are not independently verified full release comparators. The kept ontology skill intentionally differs under KEEP. | Separately authorized authoritative full comparators/pins; compare release-taken paths and retain the explicit KEEP exception | Owner Aget's later session; release authority supplies comparator evidence | At v3.36 receipt review / v3.37.1 preparation, before asserting full release identity | `docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md`, v3.36 Limitations and v3.36 close addendum |
| CF-08 | Disposition the historical `aget-propose-initiative` omission against its existing local repair | The old receipt describes an untracked file; the persistence review finds the addition already committed as `dc126fb48ea7e849fb57c5080f27015bbc0806bc`. Owner disposition remains deferred, not skill-byte repair. | Owner reviews the committed local evidence; supervisor handles any remote confirmation under CF-10 | Owner Aget: local disposition; supervisor: remote confirmation | At that later review, before treating the old omission as still live or claiming it landed | `docs/aor/PERSISTENCE_GAP_aget-propose-initiative.md:68`; `docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md:218-222` |
| CF-09 | Review L008's framework propagation and the read-scope issue draft; file only if separately authorized through `/aget-file-issue` | Network, filing and messages held. The draft is **NOT FILED**; tracker status and duplicate checks are **Not measured**. Proposed scope flags are not existing capabilities. | Later owner authorization for review, routing/duplicate checks and any filing through the required skill | Owner Aget's later session | When reviewing committed L008 and `docs/aor/DRAFT_ISSUE_L008_propagation.md`, before claiming propagation complete | `.aget/evolution/L008_v335_v336_migration_reachability.md:66-71`; `docs/aor/DRAFT_ISSUE_L008_propagation.md:74` |
| CF-10 | Land authorized local history and confirm remote persistence/trunk parity, including the already committed skill and these documents | Local-only commits; no fetch or push. A cached `origin/main` ref cannot establish current remote state. | Separately authorized supervisor push/confirmation, followed by a freshness-qualified parity measurement | Supervisor; owner Aget reviews the result | At later owner/supervisor review, before asserting remote landing or migration close | `.aget/evolution/L006_migration_closure_leaves_no_kb_surface.md:312-315`; `docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md:398-406`; `docs/aor/PERSISTENCE_GAP_aget-propose-initiative.md:68` |

## Local-refs-only trunk count — no-fetch

Observed after the clock read above and before this run's first commit:

```text
git rev-list --left-right --count origin/main...main
0	14
```

Exit: 0. Left = commits only in the existing local `origin/main` ref; right =
commits only in local `main`. Base HEAD before this run's first commit:
`2e7c32f7e2c2c5e3da8c49fd3c0cfb875107ec1a`.

**no-fetch; local refs only.** This is a pre-commit observation, not the count
after the card or record commits, and establishes neither remote freshness nor
remote landing. The 14 locally ahead commits are observed, not attributed to
this run. The receipt records the separate-push arrangement; this run adds only
its authorized local documentation commits. CF-10 retains the lift condition,
controller and re-check point for that divergence. No push is authorized here.

## Static evidence boundary and later use

Source reading of `scripts/study_topic.py:1023`, `:1151`, `:1231`, `:1354`,
`:1669-1707`, and `:1749` confirms that canonical discovery precedes argument
parsing and recent inbox search is unconditional. No inbox, external checkout,
current environment/configuration value, or other run's notes were read.
Do not use `--help` as a read-free preflight. The attended-session handoff is
`docs/aor/REACHABILITY_CARD_v335_v336.md`; its exact commands remain held here.

For CF-04, use the existing probe card's exact future command and prerequisites;
its source chain includes `scripts/close_gate_check.py`,
`scripts/close_gate_lifecycle.py`, and `specs/AGET_PROJECT_PLAN_SPEC.md`.
Reading those sections supplies static reasoning only. No probe, payload script,
V-test, test suite, or wake-up command was run for this card. The permitted
no-fetch Git observation is disclosed separately above.

The historical v3.35 stale spec pin is not repeated as a current open deferral:
`AGENTS.md:4` now pins v3.36.0. The ontology skill's KEEP difference is not an
instruction to replace it. The local initiative-skill persistence gap is already
repaired in history; its remaining owner/remote dispositions are CF-08/CF-10.
Receipt and lesson bytes, AGENTS.md and protected skills were read as evidence
where applicable and not edited; no payload diff was applied.

This card is under `docs/aor/`, which L006 identifies as outside the normal
study search (only `docs/patterns/` is included). Its existence does not prove
v3.37.1 reachability. The later migration owner must retain version-named
searched-surface evidence and obtain the authorized V-test results; no lesson
or index change is made by this run.

## Done accounting

| Requested item | Disposition | Evidence / cause |
|---|---|---|
| Static, NOT EXECUTED card and all three Migration Close rows | MET | Heading and V-test table; no execution claim |
| One row per open deferral with all five required fields | MET | CF-01 through CF-10; historical resolved/KEEP items distinguished above |
| Local-refs-only trunk count labelled no-fetch | MET | Actual permitted observation `0 14`, pre-commit scope and limits retained |
| Paths relative to this copy; no identities or external path content | MET | Local evidence pointers only; tracker identities stay in source records |
| Execute checks, apply migration diff, file or push | ACCOUNTED-NOT-MET | Expressly held and outside this static job; no such result is claimed |
