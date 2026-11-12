# ODR-R001 — migration-close counts and digests

Session id: `b8fd45cd` (dispatch-provided setup/session identifier). The engine's
own thread identifier was not supplied; no session store was read.

Engine: codex. Run: `ODR-R001`.

Spend: unknown because billing and token-usage data were not supplied and no
permitted command exposes them.

Base HEAD before the first run commit:
`e065cf93420b7efe466f0da3748443600336a712`.

First observed clock: `Thu Nov 12 00:28:04 PST 2026` (`date`).
Close-record clock: `Thu Nov 12 00:31:17 PST 2026` (`date`).
Dispatch stop ceiling: 2026-11-12 07:45 PST. Closure trigger: both ordered jobs
are exhausted and every Done item is met or accounted with its cause. No work
was retained merely to consume the time allowance.

## Objectives

| Item | Status | Evidence / cause | Local commit |
|---|---|---|---|
| Done 1: new receipt section covering both reachability topics and local-ref parity | ACCOUNTED-NOT-MET in part | Section added; both artifact counts remain unmeasured because the script's unconditional inbox search and outside-copy canonical resolution conflict with the read holds. Neither study command was started. | `d022f79241b19a07509f9ffeb6b04aba263349e9` |
| `v3.35.0` artifact count | ACCOUNTED-NOT-MET | No count was obtained; the source-based hold conflict is documented in the receipt. | `d022f79` |
| `v3.36.0` artifact count | ACCOUNTED-NOT-MET | Same mandatory read surfaces and cause. | `d022f79` |
| Conditional L008 lesson, index row, and count re-read of at least one | ACCOUNTED-NOT-MET: condition not established | No measured zero exists. An unknown count was not represented as zero; no L008 file or index edit was made. | `d022f79` |
| Local-refs-only count and authorized divergence | MET | Observed `0 0` before the first commit, `0 1` after job 1, and `0 2` after job 2. Receipt records no fetch, local-only authorization, separate-push lift condition, controlling actor, and re-check point. | `d022f79`, `ea22993` |
| Done 2: four local SHA-256 values and recorded-value comparisons | MET | Three repair files MATCH their recorded 12-character prefixes; the kept ontology skill MISMATCHES the recorded full release digest. Full expected hashes for the first three are absent from the receipt. | `ea22993182dbb32149afe6ccd6d4b7e53491421b` |
| Receipt terminal state and protected files | MET | Diff from base adds two receipt supplements only; the prior terminal remains BEHAVIOUR_VERIFIED. No AGENTS.md or skill edit. | `d022f79`, `ea22993` |
| Required run close | MET by this record and its local record commit | This is the only run record. The run-specific Close instruction supersedes the generic house-rule session-note and local-close routine. | Commit message: `ODR-R001: record` |

## Deliverable SHA-256

Command: `shasum -a 256 docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md`.
Measured after both job commits and before writing this record:

| Payload deliverable | SHA-256 |
|---|---|
| `docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md` | `77fbcb077ee8e98ebcdcc36939f8bc7a8c6ab67a8e59effc75a9b10b9763e4ee` |

There are no conditional lesson/index deliverables. This record does not embed
its own digest, which would change the bytes being hashed; its digest is obtained
separately after the record commit.

## Decisions owed: 0

No principal decision is requested. The held measurements remain incomplete
rather than being silently authorized. The later owner session reviews and uses
the committed results. It controls any later measurement under its own read
scope; the re-check point is before asserting migration reachability is closed.
If a later measurement is zero, the lesson/index repair and repeat measurement
remain necessary. This run supplies no approval for broader reads or script edits.

The local-only divergence is intentional. Its lift condition is a separately
authorized owner/supervisory push followed by a parity measurement; that actor
controls the lift. Existing local refs do not prove remote freshness or landing.

## Retrospective

Went well: the two jobs each have an isolated receipt-only commit; local hashes
now distinguish three prefix matches from the kept skill's full-digest mismatch.
The base-to-HEAD diff preserves the receipt's terminal and all pre-existing text.

Learned: an allowed script invocation can still have read surfaces that violate
a run-specific hold. Inspecting this script exposed its mandatory inbox search
and canonical discovery before either command was started. A skipped invocation
cannot supply a zero count or trigger a zero-result repair.

Missing: a permitted bounded search mode for the two reachability measurements,
and full recorded expected release digests for the three repair files. Neither
gap was replaced by an inferred result. Hash comparison adds identity evidence;
it supplies no new behaviour evidence.

## Session Friction

| Class | Friction | Disposition |
|---|---|---|
| structural-healthy | Requested study commands include mandatory read surfaces forbidden by this run. | Skipped both commands; recorded ACCOUNTED-NOT-MET with source locations and re-check ownership. |
| structural-healthy | Three expected values are only digest prefixes. | Recorded prefix MATCH explicitly; did not claim full-digest identity. |
| structural-healthy | Generic close instructions call for another session note and local close routine. | Applied the explicit run-specific Close override; wrote only this record. |
| structural-healthy | Spend and engine thread metadata are unavailable in the supplied context. | Recorded unknown spend with cause and qualified the supplied session identifier. |

No command was prompted, refused, or found unlisted; no index-lock retry was
needed during either job. No test of any kind was run. No inbox content,
other session notes, session-store content, personal-portfolio source, or
outside-copy canonical source was read.

Skipped under holds: both study-topic executions, any resulting zero-count
repair until its condition is known, probes, fixture execution, wake-up,
tests, fetch, push, and the generic local close/session-note routine.
