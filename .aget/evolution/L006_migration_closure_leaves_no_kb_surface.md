# L006: Migration Closure Leaves No KB Surface

**Date**: 2026-07-29
**Context**: v3.28.0 FLEET-SCRIPT adoption (commits 6374cb4, 155e404), verified during a same-day health check
**Category**: Fleet Upgrade, Deferral Discipline, Knowledge Retention
**Classification**: Framework (reusable across AGETs)
**Pattern**: complements supervisor:L961 (HANDOFF-Deferral Discipline), supervisor:L335 (Memory Architecture)

---

## Problem

**A hash-clean migration can be simultaneously well-executed and unfindable.**

The v3.28.0 adoption was rigorous: 4/4 payload hash-match, version triplet coherent, pytest
baseline-delta 0, and one payload item (the ENFORCEMENT release-gate guard + battery)
*deliberately* not installed because it fail-closes on a framework-release-only companion
(gmelli/aget-aget#2009). Every one of those judgements was recorded — in `.aget/version.json`
`migration_history` and in two commit message bodies.

Then, hours later, `/aget-study-topic v3.28` returned **0 artifacts across every searched
surface**: 0 L-docs, 0 patterns, 0 PROJECT_PLANs, 0 SOPs, 0 governance, 0 specs, 0 knowledge,
0 inbox. The skill's own recommendation was "this appears to be a **novel topic**."

**Quantified gap**:

| Decision made during migration | Recorded where | Visible to `/aget-study-topic` |
|---|---|---|
| ENFORCEMENT payload deferred (gmelli/aget-aget#2009) | commit body + version.json | No |
| Behavioral Smoke probes 1–5 N/A (payload absent) | commit body | No |
| `verify_deployment.py` skipped as vacuous (no M-rows) | commit body | No |
| `--no-verify` per gmelli/aget-aget#2041 hash-BLOCKER precedence | commit body | No |
| Hash-match as sole closure test (R20/R25) | commit body | No |

Five reasoned judgements, zero study-time reachability. The canonical repo holds
`RELEASE_HANDOFF_v3.28.0.md`, `CORRECTIONS_v3.28.0.md`, `DELIVERED_FILES_v3.28.0.yaml`,
`DEPLOYMENT_SPEC_v3.28.0.yaml` — none copied locally, and `docs/release-notes/` +
`handoffs/` are outside the study scope anyway (per the skill's own NOT-searched list).

**Cost**: a deferral with an upstream unblock condition (gmelli/aget-aget#2009 gets fixed) has nothing
locally that will ever prompt re-adoption. The next agent — or the next context window of
the same agent — studies the topic, is told it is novel, and re-derives or silently drops it.

**Why this is not merely "should have written notes"**: git *is* durable and *is* the audit
trail. The failure is a **surface mismatch** — the retrieval tool the fleet actually uses at
decision time does not read the surface the migration wrote to. Discipline was present;
reachability was not.

---

## Learning

### A migration is not closed by verification alone; it is closed by verification + a searched surface

**Core principle**: for any migration judgement that a *future* decision depends on, write it
to a surface `/aget-study-topic` searches. Commit messages and `version.json` are provenance,
not retrieval.

**Surfaces that are searched** (per `study_topic.py` as of v3.28.0):
`.aget/evolution/**/L*.md` (recursive) · `docs/patterns/**` + `patterns/**` ·
`planning/PROJECT_PLAN*.md` · `sops/SOP_*.md` · `governance/*.md` ·
`knowledge/**` + `ontology/**` · `specs/**` + `.aget/specs/**` · `../aget/specs/**` +
`../aget/sops/**` · `inbox/` ≤14d.

**Surfaces that are NOT searched**: `sessions/`, `workspace/`, `data/`, and `docs/` outside
`patterns/`. Also: git history, commit bodies, and `.aget/version.json`.

### The deferral test

A deferral needs a durable local surface when it has an **unblock condition someone else
controls**. Classify at deferral time:

| Deferral shape | Needs searched surface? |
|---|---|
| Blocked on upstream fix (gh#N) | **Yes** — nothing local will re-trigger it |
| Out of scope for this seat, permanently | No — version.json note suffices |
| Optional / opt-in per-agent policy | Yes if revisitable at next release |
| Superseded by a later payload row | No — the supersession is the record |

The v3.28 ENFORCEMENT deferral is row 1: gmelli/aget-aget#2009 is a framework-repo problem, its fix will
not announce itself here, and only a searched-surface note closes the loop.

### Corollary: `--no-verify` claims should be checked against installed hooks

The v3.28 commit cites `--no-verify` against payload F541/F841 lint. This repo has **no**
`.git/hooks/pre-commit` and only a `UserPromptSubmit` hook in `.claude/settings.json` —
nothing was actually bypassed. Harmless here, but a migration note that describes a bypass
that could not have occurred is a small false signal in the audit trail. Verify the guard
exists before recording that you routed around it.

---

## Protocol

### At migration close (add to the V-test block)

```bash
# 1. Verify the migration (existing practice)
python3 scripts/health_check.py
python3 -m pytest -q --deselect tests/test_init_with_patterns.py
grep -n "aget-version" AGENTS.md && jq -r .aget_version .aget/version.json

# 2. NEW — reachability test. Study the version you just adopted.
python3 scripts/study_topic.py --topic "v3.28"
#    0 artifacts => the migration is verified but unfindable. Not closed.

# 3. If 0: record the reasoned judgements to a searched surface
#    /aget-record-lesson  (framework-class -> .aget/evolution/L###)
#    and re-run step 2 to confirm the surface now answers.
```

### Deferral note minimum content

```markdown
- **Deferred**: <payload row / capability>
- **Reason**: <why it fail-closes / why out of scope>
- **Unblock condition**: <gh#N fixed | policy change | next release>
- **Who controls it**: <framework seat | supervisor | this agent>
- **Re-check at**: <next fleet upgrade | specific version>
```

---

## Anti-Patterns

❌ **Don't treat the commit message as the record of a revisitable decision**
- Git is provenance. Nobody greps `git log` at study time; they run `/aget-study-topic`.

❌ **Don't put migration reasoning only in `sessions/`**
- `sessions/` is deliberately NOT searched (2026-07-04 scope decision — noise at study time).
  A session record is the narrative; the L-doc is the retrievable finding. Write both.

❌ **Don't conclude "novel topic" from a 0-result study without reading the NOT-searched list**
- The skill prints it for a reason. 0 results can mean "unrecorded" *or* "recorded off-surface."

❌ **Don't record a bypass you did not need**
- Check `.git/hooks/` and `.claude/settings*.json` before claiming `--no-verify` was required.

✅ **Do run the version you just adopted through `/aget-study-topic` as the last V-test**
- Cheapest possible reachability check; catches the whole class.

✅ **Do classify each deferral by who controls the unblock condition**
- Upstream-controlled deferrals are the ones that silently die.

✅ **Do note which payload rows were *already at target***
- 3 of 4 v3.28 scripts needed no change. Recording that prevents a future seat from
  "re-adopting" and manufacturing a divergence.

---

## Impact

**v3.28.0 migration, as verified 2026-07-29 (independent re-run, not trusted from commit)**:

| Check | Result |
|---|---|
| Version triplet coherence | `version.json` == `AGENTS.md:3` == specs pin `AGENTS.md:4` == 3.28.0 — PASS |
| Payload hash 4/4 | exact match vs `template-worker-aget` **and** `template-analyst-aget` (own archetype) — PASS |
| pytest baseline | 7 passed / 0 failed, baseline-delta 0 — PASS |
| `health_check.py` | 13/13 HEALTHY |
| gmelli/aget-aget#1580 spec-tier fix | live-confirmed: `--topic health` returns Specs = 8 (was structurally always 0) — PASS |
| Reachability of migration reasoning | **0 artifacts** — FAIL, remediated by this L-doc |

**The gmelli/aget-aget#1580 fix is itself an instance of this lesson's shape**: `study_topic.py` advertised a
`specs` tier in its SURFACES_SEARCHED banner while no finder ever populated the key. Every
study silently reported zero specs — *manufactured absence*, indistinguishable from a genuine
gap. A tool that claims a surface it does not read produces exactly the same failure as a
migration that writes to a surface nothing reads. Same defect, opposite direction.

**Before this L-doc**: `/aget-study-topic v3.28` → 0 artifacts, "novel topic."
**After**: the ENFORCEMENT deferral, its gmelli/aget-aget#2009 unblock condition, and the hash-match
closure rule are all reachable from the fleet's standard retrieval path.

---

## Addendum (same session, +50 min): an unqualified `gh#NNNN` is itself unreachable

Acting on this L-doc's own re-check instruction cost four probes. `gmelli/aget-aget#2009` was searched in
`aget-framework/aget` (the repo named in the `@aget-canonical-specs` pin — max issue **#84**,
does not resolve), `gmelli/private-aget-framework-AGET` (issues disabled), and
`gmelli/private-supervisor-AGET` (max **#6**), before resolving in **`gmelli/aget-aget`**
(2072 issues) — the private fleet tracker, which is the destination `/aget-file-issue` routes
to but which no migration artifact names.

**gmelli/aget-aget#2009 = `gmelli/aget-aget#2009`**, OPEN, updated 2026-07-29 18:26: *"[v3.29]
release_gate_battery.sh is seat-coupled — the guard cannot be propagated until it is fixed
(blocks delivery-Goal leg 3)."* The v3.28 deferral was correct and is actively tracked at the
v3.29 milestone.

**Rule extension**: a deferral note must name **repo#number**, not `gh#number`. Bare `gh#`
resolves only against whichever tracker the reader guesses first, and this fleet has at least
four candidates with overlapping low numbers. Cheap to write, four probes to recover.

## Addendum 2: self-check against the v3.28 fleet false-green classes

`gmelli/aget-aget#2072` (v3.28 fleet XP, 31 seats) names six false-green classes, each of
which passed the check the fleet had at the time. Its general form — *"a false-green class is
an unasked question, not a missing check; adding an axis fixes the instance and does not
shorten the queue"* — is this L-doc's thesis arriving from the fleet direction. Self-check of
this seat, run 2026-07-29:

| # | Class (per #2072) | This seat |
|---|---|---|
| 1 | version without payload | **PASS** — hash 4/4 exact vs two templates |
| 2 | payload without persistence (orphans) | **PASS** — all payload paths tracked + committed, porcelain clean |
| 3 | delivered but not executed | **WAS FAILING** — `study_topic.py` had been run, `check_initiatives.py` / `close_gate_check.py` never had been. Executed this session: check_initiatives → 0 initiatives, no anomalies; close_gate_check → arg-validated, no PROJECT_PLAN target exists. Now PASS |
| 4 | `exit=0` without work | **PASS**, and demonstrated live: an attempted `timeout python3 …` probe returned `exit=0` purely because macOS has no `timeout` binary. Zero work, green exit, in this very session |
| 5 | committed but OFF-TRUNK | **WAS FAILING** — v3.28 sat 2 commits ahead of `origin/main` for ~6 hours under ruling R6 ("local commit only, NO push"). Every local axis was green; the fleet could not see the release. Closed by push `474f5fd..085af51` |
| 6 | `@aget-canonical-specs` stale | **PASS** — pinned to v3.28.0 by `155e404`, which is itself the class-6 remediation |

**Two of six were live at this seat**, and neither was visible to `health_check.py` (13/13
throughout) or to the migration's own V-test block. Class 5 is the sharper one: "committed"
and "landed" are different predicates, and a deliberate no-push ruling makes a seat
indistinguishable from a failed one until someone diffs per-element rather than re-summing an
aggregate (#2072's central finding).

**Third V-test, from class 5**: `git rev-list --left-right --count origin/main...main` must
read `0 0` at close, or the close note must state the authorized divergence *and* its lift
condition. Reachability (this L-doc) + persistence (class 2) + trunk-parity (class 5) are
three distinct questions; passing any two of them says nothing about the third.

## Addendum 3 (peer review, same day): the citation rule was half a rule

`private-supervisor-AGET` reviewed this L-doc and applied its `repo#number` finding to its own
corpus: 355 bare `gh#` citations across 28 cross-seat-readable files, 0 in the collision range
against `aget-framework/aget` (max #84), so their cost is probes rather than wrong answers.

Two things follow, both of which land back here:

1. **Their proof is one-axis.** It establishes no collision *against that one tracker*. The
   resolution target is whatever tracker the **reading** seat defaults to — `/aget-file-issue`
   routes private seats to `gmelli/aget-aget` (2072+) and public seats to `aget-framework/aget`
   (84). Identical text is unresolvable at one seat and correct at another. Establishing the
   general claim needs the max-issue number of every default tracker, not one. This is the
   `#2072` shape — an instrument hardened on one axis, never asked about the second — reported
   by the seat that wrote that lesson.

2. **This L-doc committed the severe variant.** As first written it cited bare `L961`, `L335`,
   `L669`, `L51` while this seat holds only L001–L006. A bare `gh#` at this seat fails loudly;
   a bare `L###` fails today and resolves **plausibly wrong** the moment this seat files its
   own L335. Corrected in place to `supervisor:L###` on their existing convention rather than
   inventing a second one. AGENTS.md §Migration Close extended from issues-only to both.

**Rule, final form**: cross-seat citations are qualified or they are not citations. Issues
`repo#number`; learnings `seat:L###`. The failure mode that matters is not the unresolvable
reference — it is the one that resolves, to the wrong thing, silently.

## Addendum 4 (v3.29.0 close, 2026-08-02): a test can pass by measuring the wrong file

The **v3.29.0** upgrade ran this L-doc's own three V-tests. Two failed on arrival and both
were remediated in-session; a third finding is a new false-green shape worth naming.

**v3.29.0 payload** (4 files, all hash-verified):

| File | Source ref | sha256 |
|---|---|---|
| `docs/POSITION_agents_instruction_reach_and_self_amendment.md` | canonical main | `76d0548d9bf2b539dc077b9c1067297c71fbbbb8d79bfcbce25b542ddc6aaaa1` |
| `scripts/check_agents_instruction_reach.py` | canonical main | `6ff773f74be174a150964b953d1359bf113a5c72677cfc85016acd387fb85d5e` |
| `scripts/study_topic.py` | canonical **tag v3.29.0** | `86b2632cdef30fa7e9b39532af2cff2d40a3d302cca81dbd604c459668d9de40` |
| `tests/test_study_topic_purpose_recency_rendering.py` | canonical **main**, supersedes tag `0c965421…` | `e41c7bdb53ba1545d3ba0375717d5fc9a3074a33c51d91d515d163c009473f7c` |

### New false-green shape: target-selection by sibling-preference

The **tagged** copy of `test_study_topic_purpose_recency_rendering.py` selected its subject as
`../aget/scripts/study_topic.py` when that path existed, falling back to this seat's own
`scripts/study_topic.py` only otherwise. At any seat checked out beside a canonical clone, the
test suite would run green while measuring **the framework's file, not the seat's** — a payload
could be missing, stale, or corrupt and the test would still pass. The main-branch copy
(taken here) hard-defaults to the receiving seat and keeps the sibling path only behind an
explicit `AGET_STUDY_TOPIC_SCRIPT` override for falsifier probes, plus two new tests that
assert the selector itself.

**Verified locally, not taken on report**: this seat's sibling path
`/Users/gabormelli/github/aget/scripts/study_topic.py` does **not** exist, so the tagged copy
would have fallen back correctly and the misfire never fired here. The defect was latent at
this seat, live at any seat that clones canonical as `../aget`. Recording it because latency is
a property of the checkout layout, not of the test — one `git clone` away from firing.

This is `gmelli/aget-aget#2072` class 3 ("delivered but not executed") rotated one turn:
*executed, and against the wrong target*. A green suite answers "did the assertions hold" — it
does not answer "on which file". Add the second question: for any test that resolves its
subject at runtime, assert the resolution.

### Triplet incoherence survived the first dispatch

The first v3.29.0 dispatch pinned `version.json` and `AGENTS.md` (both lines — `@aget-version`
and the `@aget-canonical-specs` v-pin) but omitted `manifest.yaml` (SOP_fleet_upgrade step 4).
The seat sat at `version.json` 3.29.0 == `AGENTS.md` 3.29.0 != `manifest.yaml` **3.27.0** — two
of three green, and every check that reads only version.json or AGENTS.md reported a clean
upgrade. **The gate is triplet coherence, not "the version file changed."** Note the drift was
two minors deep: manifest.yaml had also been missed at v3.28.0, and nothing surfaced it,
because no V-test read that third file.

### Reachability, re-run

`python3 scripts/study_topic.py --topic "v3.29.0"` returned **0 artifacts** at close — the same
failure this L-doc was written to catch, recurring one release later at the same seat. The
protocol worked (the V-test fired); the habit had not yet formed (nothing wrote the surface
until the V-test complained). Remediated by this addendum.

### Deferral re-check — carried forward

L006's open deferral said *re-check at the v3.29 fleet upgrade*. Re-checked 2026-08-02:
**`gmelli/aget-aget#2009` is still OPEN** (updated 2026-07-30). The v3.28 ENFORCEMENT payload
(release-gate firing guard + battery) therefore remains **not installed**, unchanged reason
(`release_gate_battery.sh` seat-coupling), still framework-seat-controlled, **re-check at the
v3.30 fleet upgrade**. Recorded here rather than only in `version.json` precisely because
nothing local will re-trigger it.

### Trunk parity at this close

`git rev-list --left-right --count origin/main...main` = `0 3` — authorized divergence: the
dispatch ruled **DO NOT PUSH** (push is a separate outward action requiring its own
authorization). **Lift condition**: principal or supervisor authorizes the push. Until then
this seat is class-5 indistinguishable-from-failed to any fleet-side observer.

## Integration Points

- **Applies to**: every fleet upgrade / self-upgrade close (SOP_fleet_upgrade Gate-1)
- **Interacts with**: supervisor:L961 (HANDOFF-Deferral Discipline — this is the retrieval half of it),
  supervisor:L335 (Memory Architecture — harness vs KB taxonomy), supervisor:L669 (dedup before filing),
  `gmelli/aget-aget#2072` (false-green class corpus — same thesis, fleet-side)
- **Skill surface**: `/aget-record-lesson` at migration close; `/aget-study-topic <version>`
  as the reachability V-test; `git rev-list --left-right --count origin/main...main` as the
  trunk-parity V-test
- **Open deferral tracked by this L-doc**: v3.28 ENFORCEMENT payload (release-gate firing
  guard + battery), blocked on **`gmelli/aget-aget#2009`** (re-checked 2026-08-02 at the
  v3.29.0 close — still OPEN, `release_gate_battery.sh` seat-coupling), controlled by the
  framework seat, **re-check at the v3.30 fleet upgrade** (see Addendum 4).

---

## Related Learnings

- L003: Repository Planning Protocol (planning artifacts as durable surface)
- L005: File-Based Coordination Protocol (files as ground truth over conversation — same
  principle, applied to coordination rather than retention)
- L001: Agent Identity Awakening (version coherence as identity)

---

## Validation

**supervisor:L51 Compliance Check**:
- ✅ Problem with quantified waste (5 judgements, 0 study-time reachability)
- ✅ Learning with protocol-first framing (searched-surface rule + deferral test)
- ✅ Protocol with copy-paste commands (reachability V-test, deferral note template)
- ✅ Anti-patterns in ❌/✅ format (4 don'ts, 3 dos)
- ✅ Impact with before/after (0 artifacts → reachable) and independent verification table
- ✅ Integration points (SOP_fleet_upgrade Gate-1, supervisor:L961/supervisor:L335 linkage, open deferral)
- ✅ Related learnings

**Note**: `.aget/evolution/index.json` does not exist in this agent; Step 5 of
`/aget-record-lesson` (index update) was skipped as non-applicable. ID assigned by
max-existing + 1 (L005 → L006); `health_check.py` duplicate-ID check confirms no collision.

---

**Generated**: 2026-07-29
**Session**: v3.28 health check + migration review (post-adoption, same day)
**Significance**: First L-doc to treat *retrievability* as a migration exit criterion rather
than a documentation nicety

## Addendum 5: missed ENFORCEMENT re-check carried forward (ODR-R003)

Observed clock: `Thu Nov 12 00:52:44 PST 2026` (`date`). Static local review
only; no payload, retrieval command, or test was executed.

The **v3.30.0 re-check was missed**. Addendum 4's deferral at L006:301-308
and the integration entry at L006:326-329 still name that migration as the next
check. The file's local history has no later carry-forward before this addendum.
`.aget/version.json` records subsequent adoption through **v3.36.0**:
v3.30.0, v3.32.0, v3.33.1 (including the v3.33.0 payload), v3.34.0,
v3.35.0, and v3.36.0. Thus the documented re-check remained overdue across
those recorded migrations. No separate v3.31.0 adoption is recorded in that
history. This is a gap in the local carry-forward record, not a reconstructed
upstream issue history.

### Current local file-listing evidence

```text
ls scripts
rg --files --hidden --no-ignore -g '*release*gate*' -g '*release*guard*' -g '*enforc*' -g '*ENFORC*' scripts tests .claude .aget
ls .aget/tools .claude/hooks .git/hooks
```

- **Battery: absent from the listed installation surfaces.** No
  `release_gate_battery.sh` or other `release*gate*` file was listed.
- **Release-gate firing guard: not found in those listings.** No
  `release*guard*` file was listed; `.claude/hooks/` contains only `README.md`
  and `.git/hooks/` only sample hooks. `.aget/tools/` lists no release-gate
  guard or battery.
- The enforcement-name matches are `scripts/check_enforcement_claims.py`,
  `tests/test_health_check_spec_enforcement.py`, and their cache files. Their
  presence does not establish delivery of the deferred guard and battery.

The scoped file listings establish no local ENFORCEMENT guard/battery
installation. They do not establish upstream availability or runtime behaviour;
no broader filesystem search or execution was performed.

### Deferral disposition

- **Deferred:** adoption of the v3.28 ENFORCEMENT release-gate firing guard and
  battery, plus confirmation that the original seat-coupling blocker is resolved.
- **Tracker reference:** the issue tracked at L006:326.
- **Upstream issue status:** **not measured: network held**. The historical
  OPEN observation in Addendum 4 is not a current status measurement.
- **Reason:** the last recorded blocker is the battery's dependency on a
  framework-release-only companion; local listings do not prove it fixed.
- **Unblock condition:** the framework Aget supplies a receiver-usable payload
  and confirms resolution of the blocker; any later adoption and execution must
  occur under that session's authorization.
- **Controller:** the framework Aget controls the upstream correction and
  delivery. The owner Aget's later session reviews the carry-forward and local
  adoption decision.
- **Re-check at:** the **v3.37.1 migration**. Review the issue tracked at
  L006:326 and the delivered guard/battery then; retain an explicit deferral if
  the correction or authorized measurement is still unavailable.
