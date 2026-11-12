NOT EXECUTED

# Reachability card: v3.35.0 and v3.36.0

Run: ODR-R003. This is a static handoff for an attended owner session.
Neither measurement command was started. The existing L008 lesson and index
entry supply candidate retrieval evidence, not a measured artifact count.

## Exact measurement commands

```text
python3 scripts/study_topic.py --topic v3.35.0
python3 scripts/study_topic.py --topic v3.36.0
```

| Topic | Execution | Artifact count |
|---|---|---|
| v3.35.0 | NOT EXECUTED | Not measured |
| v3.36.0 | NOT EXECUTED | Not measured |

## Read authorization required before execution

The owner must authorize the script's actual read scope in an attended session.
The receipt's code-reading evidence is
`docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md:268-276`.
Static inspection of this copy's `scripts/study_topic.py` confirms these
boundaries; no external directory or inbox content was inspected for this card.

| Surface | Code evidence and authorization needed |
|---|---|
| Canonical roots outside this copy | `_resolve_canonical_spec_roots` at `scripts/study_topic.py:1023` first considers `AGET_CANONICAL_ROOT`, then `.aget/config.json` keys `study_topic.canonical_root` or `canonical_root`. A successful declaration selects that root; otherwise discovery can enumerate immediate sibling directories and probe the bounded `../../aget-framework/aget` layout. Authorize the actual selected root, or the directory enumeration and marker probes needed to discover it. No declaration's current value or external root's presence is asserted here. |
| Canonical specification content | Discovered layouts can expose `../<sibling>/specs/` or `../<sibling>/aget/specs/`, identified by `AGET_SESSION_SPEC.md`, or the corresponding specs directory in an explicitly selected or bounded framework root. `find_specs` at `scripts/study_topic.py:1231` searches canonical roots alongside local specs. Authorize reads of the resolved specification tree before running. All example paths here are relative to this copy. |
| Canonical pattern content | `find_canonical_pattern_roots` at `scripts/study_topic.py:1151` derives `docs/patterns/` beside each resolved `specs/` directory. Authorize those external pattern reads as well as specs; choosing a canonical root does not limit the search to specifications. |
| This copy's inbox | `find_inbox` at `scripts/study_topic.py:1354` recursively considers `inbox/**/*.md` and reads recent items, using a 14-day modification-time window. `main` calls it unconditionally at `:1749`. This run forbids repository-wide inbox reading; an attended session must authorize that surface separately. |
| Remaining default local search | The commands also search local evolution, patterns, project plans, initiatives, SOPs, governance, specs, knowledge, and ontology. The owner must authorize that default local scope rather than treat this run's named-file reads as permission for it. |

Canonical surface resolution begins at `scripts/study_topic.py:1669-1670`,
before argument parsing. The available arguments at `:1684-1707` offer no
inbox exclusion or local-only read boundary. Even a help invocation is not a
read-free scope check. `AGET_STUDY_ROOT` can also redirect the agent root
(`:47-53`); the attended session must confirm the commands target this copy.
No environment or configuration change is authorized by this card.

If any required read remains held, leave the commands unexecuted and record
**Not measured** with the cause. Do not run a modified search or use a substitute
counter as the result of either exact command. No authorization permits access
to a surface still prohibited by that session's own rules.

## Pass rule and conditional repair

For **each** topic, retain the exact command, its reported artifact count, the
searched/unavailable surfaces, and the evidence pointer in the receipt or lesson.
The reachability pass rule is **at least one artifact per topic** from an
authorized execution. A successful process exit alone is not the pass rule.
**Not measured is not zero**; an unavailable or incomplete search must retain its
scope limitation rather than become an absence claim.

Only if an authorized measurement actually returns **zero** for either topic,
repair the existing
`.aget/evolution/L008_v335_v336_migration_reachability.md` and its
`.aget/evolution/index.json` entry through the applicable lesson procedure.
Preserve the version names, migration commits, receipt pointer, and limitations;
do not allocate a duplicate lesson merely because L008 already exists. Repeat
the affected exact measurement within the same authorized scope and retain its
new result. The existence of L008 alone does not satisfy this step.

Source: `.aget/evolution/L008_v335_v336_migration_reachability.md:60-65`;
the receipt's migration-close counts section records the original conditional
lesson/index repair. No zero-result repair is triggered by this static card.

## Deferred action

Deferred: both measurements, result retention, and any zero-result repair and
repeat measurement. Cause: mandatory reads exceed this unattended run's scope.
Unblock condition: an attended owner session authorizes the actual reads.
Controller: that owner session. Re-check there, before claiming measured
reachability or migration closure. This card grants no execution permission.
