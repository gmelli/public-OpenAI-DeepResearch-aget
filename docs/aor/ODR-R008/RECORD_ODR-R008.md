# RECORD ODR-R008 — v3.38 eligibility prep (own tree, no install)

- Date: 2026-12-03 (PST)
- Goal kind: deliver. The tree must be eligible for a v3.38 kit card (clean tree, no escaping links, a single line of history, failures at baseline).
- Serves: no plan or initiative by ID in this repository (gap recorded). The upstream plan is the Supervisor's v3.38 fleet migration plan.

## Blocker (paths and kinds only)
| Kind | Path / ref | Reading |
|------|------------|---------|
| Divergent history | `main` vs `origin/main` | ahead 26, behind 1; merge base e065cf9 |
| Duplicate patch | local 44f66c5 ≡ origin 7aee602 | identical patch-id; one file: `.claude/skills/aget-close-session/SKILL.md` |
| Working tree | `.` | clean; ignored caches only |
| Links | `CLAUDE.md -> AGENTS.md` | internal, not escaping |
| Tests | `tests/` | 634 passed, 2 skipped, 0 failed |

## Decision
HOLD. Only a history rewrite clears the blocker: a rebase onto origin/main, which drops the patch-identical duplicate. The run's gates reserve that for the principal. A merge commit was rejected because it would break "single line of history" in a repo that has 0 merge commits.

Predicted rebase outcome: conflict-free, the final tree is unchanged, and the result is linear with behind 0.

## Outcome (after the principal's line)
The principal authorized a rebase onto origin/main that drops the patch-identical duplicate, with no push.
- Executed: Git skipped the duplicate as already applied, and 26 commits were replayed with no conflicts.
- Final tree: identical to the pre-rebase tree (same tree hash).
- History: linear, behind 0, 0 merge commits. Working tree clean.
- Tests: 634 passed, 2 skipped, 0 failed.
- Nothing was pushed.
