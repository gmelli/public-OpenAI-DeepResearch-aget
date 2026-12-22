# Disposition of CF-06, CF-07 and CF-09 (2026-12-21)

Attended owner session. The owner gave a batch GO. This follows `DISPOSITION_CF-02-03-04-05-10.md` and
updates the rows in `V3371_CLOSE_CARRYFORWARD.md`, which stays as written.

| ID | Disposition | Result |
|---|---|---|
| CF-06 | **Closed** | v3.35.0 release identity established for every file taken from the release |
| CF-07 | **Closed** | v3.36.0 release identity established for every file taken from the release |
| CF-09 | **Review done, filing not needed as a separate issue** | Every mechanism claim still holds. Recommended route: a comment on `gmelli/aget-aget#3413` (`DRAFT_COMMENTS_2093_3413.md`), which needs the owner's approval |
| CF-01 | Still open | `gmelli/aget-aget#2009` is open. Framework controls it. Re-check at the next migration |

## CF-06 and CF-07: how it was measured

Git blob ids at each migration commit were compared with the same paths at the release tag, in both
`aget-framework/template-analyst-aget` and core `aget-framework/aget`. The peeled tags were read from GitHub and
match the pins in the receipt.

| Release | Commits | Files matching a release blob | Differ, as recorded |
|---|---|:-:|---|
| v3.35.0 | `a9e801d`, repair `e210251` | 14 | `.aget/version.json`, `AGENTS.md`, `manifest.yaml` (merged) |
| v3.36.0 | `e3850ac`, late skill `dc126fb` | 32 | the same three, `scripts/study_topic.py` and the migration contract (merged) |

- `tests/test_propose_actions_classify_hardening.py` differed at `a9e801d` by the three bytes the receipt
  records. It matches after the repair.
- `scripts/study_topic.py` was not changed by the v3.35.0 commit. It keeps this repository's own lines.
- `aget-expand-ontology` was kept on purpose at v3.36.0 and is not counted.
- Limit: this shows the files are the release's bytes. It says nothing about how the release behaves.

## CF-09: claims rechecked at v3.39.1

| Claim in `DRAFT_ISSUE_L008_propagation.md` | Result |
|---|---|
| Canonical sources are resolved before arguments are parsed | **Holds**. With `--help`, the resolver ran before the help text was printed |
| The recent inbox is always searched | **Holds** (`scripts/study_topic.py:1749`) |
| No argument excludes the inbox or limits reads to this copy | **Holds**, from the full argument list |
| v3.35.0 and v3.36.0 reachability cannot be measured | **Outdated**. Measured 2026-12-21 in an attended session: 2 local matches each |
| Any one artifact satisfies the rule | **Outdated**. `AGENTS.md` now requires a match in this repository (L009) |
