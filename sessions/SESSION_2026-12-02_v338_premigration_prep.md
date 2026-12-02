# Session 2026-12-02 — v3.38.0 pre-migration preparation

**Trigger**: Supervisor request (DISPATCHALL, principal-selected). Push disabled; local commits only.
**Routines not run**: wake_up.py, wind_down.py, close-session (record written by hand).

## 1. Base
- Working tree was clean at start; nothing of mine was uncommitted.
- Ignored output (`.pytest_cache/`, `__pycache__/`, `.aget/checkpoints/`, `.session_state.json`,
  `workspace/`, `.claude/settings.local.json`) is already ignored; no new ignore rules needed.
- Copy hazards: none. No named pipes or sockets. One symlink, `CLAUDE.md -> AGENTS.md`, stays inside the repo.
  No ignored path holds an AGENTS.md or CLAUDE.md.

## 2. Test repair
- `tests/test_wave_repairs.py:308`: the exact line was present once. I retargeted it to `run_health_process`
  with a fallback to `subprocess.run`. Commit `d230bb9` contains only that change; 30/30 tests pass.

## 3. Receiver dispositions (reply only; no files edited)
Baseline: `template-analyst-aget` at local checkout (v3.37.x); this seat is pinned at v3.36.0.

| File | State here | Disposition |
|------|-----------|-------------|
| `scripts/wind_down.py` | Carries local wave repairs (skip-aware denominator, `checks_skipped`, pending-work rendering) | MERGE: use the release file as the base (its repairs are required). Then run `tests/test_wave_repairs.py` and re-port any local repair that the release dropped |
| `scripts/health_check.py` | Carries the D-prime `skipped` discriminator | MERGE: release file as the base, then re-run the wave-repair and health tests and re-port anything missing |
| `scripts/wake_up.py` | Byte-identical to the template | TAKE |
| `tests/conftest.py` | Absent here | TAKE (the git-location isolation block is required) |
| root `conftest.py` | Absent in both | Not applicable |
| `.github/workflows/` | Absent here; template ships `ci.yml` | KEEP absent, pending a principal decision (public repo; CI would run on push) |
| `governance/*.md` | Agent-authored bodies | KEEP the bodies; MERGE only release header stamps |
| `.aget/identity.json` | Agent identity | KEEP |
| `.aget/*/*.yaml` | Agent 5D config; no aget_version stamps | KEEP; take only stamp lines if the release adds them |

## 4. Unpushed work
- `origin/main` (7aee602) and local `main` have diverged (merge-base e065cf9).
- 44f66c5 has the same patch-id as 7aee602, which is already on origin. Rebase local main onto origin/main
  before pushing; the rebase drops 44f66c5 automatically. Do not push it as is.
- ODR-R001..R007 (22 commits): a scan found no private portfolio names, user paths or emails. The 2026-12-02 ruling
  published only the boundary fix, so publishing these to this public repo needs an explicit principal GO.
- d230bb9 and this record are ready once the rebase is done.
