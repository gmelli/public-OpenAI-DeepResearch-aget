# DRAFT - NOT FILED; superseded 2026-12-21

Reviewed in `DISPOSITION_CF-06-07-09.md`. The mechanism claims still hold; the claim that reachability cannot
be measured is outdated. Recommended route: the shorter comment for `gmelli/aget-aget#3413` in
`DRAFT_COMMENTS_2093_3413.md`, not a separate issue. The original draft is kept below.

---

**Title:** Allow explicit read scopes for migration reachability measurement

Run: ODR-R003. Static issue payload for later owner review. No issue was filed,
no tracker was queried, and no script was changed or executed.

## Problem

The retrieval script's mandatory read surfaces block migration reachability
measurement under scoped or unattended holds. The normal v3.35.0 and v3.36.0
commands can resolve canonical sources outside the receiving copy and
unconditionally search its recent inbox. The current interface provides neither an inbox exclusion nor a
boundary that confines reads to the copy. Canonical resolution also precedes
argument parsing, so a caller cannot use a help invocation as a read-free
preflight.

Consequently a run authorized to inspect migration evidence, but prohibited from
reading inbox content or external checkouts, must leave the required measurement
**Not measured**. That is an execution constraint, not a measured zero. Writing a
version-named lesson preserves candidate evidence but cannot establish the
required retrieval count.

## Evidence

- `.aget/evolution/L008_v335_v336_migration_reachability.md:31-36` records
  both unmeasured counts and the read-scope conflict.
- `.aget/evolution/L008_v335_v336_migration_reachability.md:60-65` defers
  measurement to an attended owner session and makes further repair conditional
  on an actual zero result.
- `.aget/evolution/L008_v335_v336_migration_reachability.md:66-71` records
  the framework-propagation trigger and separately authorized later filing.
- `docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md:268-276`
  records the code-reading evidence: canonical resolution before argument
  processing, possible external checkout discovery, unconditional inbox search,
  and no argument to exclude inbox or require reads to remain in this copy.
- Local source confirms the mechanism at `scripts/study_topic.py:1023`
  (canonical resolver), `:1354` (recursive recent inbox search), `:1669-1670`
  (resolution before parsing), `:1684-1707` (arguments), and `:1749`
  (unconditional inbox finder). Canonical roots also supply external
  `docs/patterns/` content through `:1151`.

No refused execution or observed zero-result search is claimed. The measurements
were held before execution. The static handoff is
`docs/aor/REACHABILITY_CARD_v335_v336.md`.

## Proposed ask

Provide a supported read-scope contract for the retrieval script and define how
migration closure records a measurement made under that contract:

1. Parse the requested scope before canonical discovery or content reads. Offer
   a preflight that describes intended surfaces without opening held content or
   enumerating external checkouts.
2. Allow an explicit boundary for local reads and an explicit inbox exclusion.
   External canonical reads should require a declared, authorized root when
   broader discovery is held. A local boundary must cover discovery and marker
   probes as well as document reads.
3. Report searched, excluded, held, and unavailable surfaces distinctly. Keep
   **Not measured** separate from a completed zero-result measurement; retain
   scope and per-topic counts with the result.
4. Document whether a bounded measurement can satisfy the migration reachability
   gate, and under what authorization. A reduced search must not silently claim
   the coverage of the current default commands. The normal pass rule remains
   at least one artifact per topic from an authorized measurement; an exit code
   or a lesson's existence alone is insufficient.

These are proposed capabilities, not existing flags or permission to bypass a
hold. The draft requests framework support and an explicit closure rule; it does
not alter the script, current gate, or either migration's recorded disposition.

## Later disposition

Deferred: owner review and any filing through `/aget-file-issue`. Cause: this
run holds network, issue filing, and messages. Unblock condition: a later owner
session separately authorizes filing under that skill. Controller: the owner
session. Re-check when reviewing the committed L008 lesson and this draft.
Tracker status and duplicate-issue checks are **not measured: network held**.
No filing destination, identity, or issue reference is supplied by this draft.
