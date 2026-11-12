# RUN · v3.35/v3.36 reachability lesson and v3.36 close addendum

Run: **ODR-R002**. Engine: codex.

Session id: the engine thread/conversation identifier is not exposed in the
available run metadata. The dispatch supplies launch/setup session `b8fd45cd`;
that identifier is not asserted to be this engine thread's identifier. No session
store was read.

Spend: unknown because no spend or billing metadata is exposed through the
commands authorized for this run.

First observed clock: `2026-11-12T00:38:40-0800 PST` (`date`).
Close clock observed: `2026-11-12T00:42:20-0800 PST` (`date`).
Stop condition: both ranked jobs are complete and the next-job list is exhausted,
before the dispatch's `2026-11-12 07:45 PST` deadline.

Base HEAD before the first run commit:
`84e946819c9533f52bd4ea6bf2a860114e186748`.
The initial working tree was clean.

## Objectives

| Item | Disposition | Evidence / cause |
|---|---|---|
| Done 1: new L008 lesson naming v3.35.0, v3.36.0, the three migration commits, and the receipt; index entry and next_id 8 → 9 | **MET** | `ad257a99b6a33064cb6ffed275b0a756fc942d7f`; exactly `.aget/evolution/index.json` and `.aget/evolution/L008_v335_v336_migration_reachability.md` committed |
| Done 2: append v3.36 close addendum with all 18 local SHA-256 values, kept-skill comparison, and local-ref parity plus authorized divergence/lift condition | **MET** | `d7af466a52c5de7ee12bfb20f29b7f79f30cf4d0`; exactly `docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md` committed |
| Run close: one record at the specified path, with objectives, hashes, decisions, retrospective, and friction | **MET** | This record is the sole close artifact, committed separately as `ODR-R002: record` |
| Actual reachability measurements for both versions | **ACCOUNTED-NOT-MET** | Explicit hold: `scripts/study_topic.py` is reserved for an attended session; no count or positive search result is claimed |

The lesson was classified **Framework** before writing: its corrective rule
applies across agents and domains and improves migration verification. The local
`.claude/skills/aget-record-lesson/SKILL.md` was read as text and followed for
context, classification, next-ID lookup, template, propagation assessment,
index update, and completion reporting. Its unlisted `jq` command was skipped;
allowed `cat` supplied the existing `next_id: 8`. The Step 4.5 propagation
trigger is recorded in L008; external filing was skipped under the explicit
no-issue/no-network/no-message holds.

## Deliverable SHA-256

Command: `shasum -a 256` over the three job deliverables, after both job commits
and after the close clock read above.

| Deliverable | SHA-256 |
|---|---|
| `.aget/evolution/index.json` | `e4ed3c8ca542db5fc2ca58748be5490fd936fae8c22cecd3d824408d3336b00f` |
| `.aget/evolution/L008_v335_v336_migration_reachability.md` | `9e53a3b784f021f4134fb8fb3e161c5cf23d02fcbf268afb902d230442c7fe9c` |
| `docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md` | `6b5c16f89fd357a5ec1cb0a2f80f08640f48a624c58a486dd722beb2c6ab4aab` |

The record's own final SHA-256 is measured after committing it and retained in
the run output; embedding that whole-file digest here would change its input.

## Local parity and remaining owner work

The addendum records local-ref count **`0 4`**, observed after `ad257a9` and
before `d7af466`. The close preparation re-read returned **`0 5`** after the two
job commits and before this record's commit. Both used only
`git rev-list --left-right --count origin/main...main`; no fetch was run.
The record adds another local commit. No remote-freshness or landing claim is
made.

Authorized divergence: these commits remain local under the dispatch's no-push
hold and the receipt's separate supervisor push arrangement. Lift condition:
a separately authorized supervisor push and subsequent parity measurement.
Controller: the supervisor. Re-check at owner/supervisor review before claiming
remote landing or migration close.

Deferred reachability measurements: the attended owner session controls the
unblock, which requires authorization for the search's actual read scope.
Re-check at that session before asserting measured reachability for v3.35.0 or
v3.36.0. Deferred lesson-first filing: the owner session controls separately
authorized `aget-file-issue` use; re-check when reviewing L008. No new review
request or external message was sent. The owner session's later work is review
and use; this run has no incomplete ranked job.

## Decisions owed: 0

No act requiring a new principal decision was encountered. The existing owner
review, attended measurements, and supervisor-controlled push remain follow-up
work under their own authorization.

## Retrospective

What went well: the exact-file commits kept the lesson/index job and receipt job
separate. The addendum supplies all 18 current local digests and records that the
kept ontology skill differs from the receipt's full release digest. Protected
files were unchanged, and no unrelated path entered a commit.

What we learned: a version-named evolution artifact and a measured retrieval
result are separate evidence. A held query leaves an unknown count. Local hashes
also remain distinct from release identity and behavioural acceptance.

What was missing: an attended reachability measurement, independently verified
release comparators for the other payload paths, remote-freshness evidence, and
engine thread/spend metadata. None was inferred or fabricated.

## Session Friction

| Friction | Class | Disposition |
|---|---|---|
| Search read scope conflicts with unattended holds | structural-healthy | Measurement remains explicitly unverified; attended owner follow-up recorded |
| Skill names unlisted `jq` and a prohibited external filing path | structural-healthy | Neither executed; allowed index read used, propagation deferral recorded |
| Engine thread identifier and spend are unavailable | structural-healthy | Unknowns recorded with cause; no session-store access |
| Local commits require separate supervisor push | owed | Authorized divergence, controller, lift condition, and re-check recorded |

No command was prompted or refused; no index lock occurred. The expected absent
new-lesson path returned an ordinary `ls` missing-file result before creation.
`git diff --no-index` returned its normal difference status when displaying the
new lesson. No test was run.

The run-specific Close instruction supersedes the generic house close template:
this is the only session record, and no local close-session skill was invoked.
Skipped under holds: wake-up, `scripts/study_topic.py`, tests and probes,
health/telemetry/retention routines, external-source and release/tag checks,
fetch, push, issue filing, review requests, and protected-file edits.
