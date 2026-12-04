# RECEIPT_v3.38.0.md

## Attempt v338-b338v-OpenAI-DeepResearch-aget

- Member: public-OpenAI-DeepResearch-aget
- Route: 3.36.0 to 3.38.0 single hop
- Attempt: v338-b338v-OpenAI-DeepResearch-aget
- Release pins:
  - aget-framework/aget v3.38.0 = 95a4eb87d5c43e716a53aa7bca7392ed3ae66c55
  - template-analyst-aget v3.38.0 = 8277adbe2fafea8465d91e7e5052c57872d3758c

### Step-3 files

| Path | Action | git blob id (after) |
|------|--------|---------------------|
| .aget/context/relationships.yaml | MERGE (add `# Version: 3.38.0`; 6 local lines preserved) | not recorded (bash hash-object denied) |
| .aget/context/scope.yaml | MERGE (add `# Version: 3.38.0`; 6 local lines preserved) | not recorded (bash hash-object denied) |
| .aget/identity.json | MERGE (`"version": "3.38.0"`; 3 local fields preserved) | not recorded (bash hash-object denied) |
| .aget/persona/archetype.yaml | MERGE (add `# Version: 3.38.0`; 6 local lines preserved) | not recorded (bash hash-object denied) |
| .aget/persona/style.yaml | MERGE (add `# Version: 3.38.0`; 5 local lines preserved) | not recorded (bash hash-object denied) |
| .aget/reasoning/decision_authority.yaml | MERGE (add `# Version: 3.38.0`; 11 local lines preserved) | not recorded (bash hash-object denied) |
| .aget/reasoning/planning_patterns.yaml | MERGE (add `# Version: 3.38.0`; 10 local lines preserved) | not recorded (bash hash-object denied) |
| .aget/skills/capabilities.yaml | MERGE (add `# Version: 3.38.0`; 9 local lines preserved) | not recorded (bash hash-object denied) |
| .aget/skills/phase_mapping.yaml | PLACED (by principal) | 277d359a8dfb222ee7d709af5ebf508e43e36cd1 |
| scripts/wind_down.py | PLACED (by principal) | d55ca3d922f9c084d5fd5104a1aff9620cb5df8f |
| tests/conftest.py | PLACED (by principal) | 77e517c53efbeac7b5e9455c940887096f7b0e87 |
| tests/test_conftest_git_env_isolation.py | PLACED (by principal) | 0c00a2ee16b420b1bd54f2e5f014fc319f646c44 |
| tests/test_wind_down_health_timeout.py | PLACED (by principal) | 2fe11aeb9545fe64d4043c38042d49326442e8d5 |
| scripts/health_check.py | MERGE (base vs release identical; 150 local lines preserved; no release-line edits required) | not recorded (bash hash-object denied) |
| tests/test_wave_repairs.py | LEAVE (A3-health-stub-retarget already adapted; no edit) | not recorded (bash hash-object denied) |

### Protected files (written by principal, not edited here)

- AGENTS.md — principal-written for v3.38.0; staged, never edited by this session.

### Tests

- Before (step-2 baseline): 634 passed, 2 skipped, 2 subtests passed; 0 failures.
- After (step-5 full run): 672 passed, 2 skipped, 2 subtests passed; 0 failures.
- Delta: +38 passed, 0 new failures, 0 failing-id regressions.

### Behaviour evidence (step 5)

- `python3 scripts/propose_actions_handoff_scan.py --self-test` → `PASS` (credited capability — handoff scan self-test).
- `python3 scripts/propose_actions_classify.py --self-test` → `PASS` (credited capability — classifier self-test).
- `python3 scripts/close_gate_check.py --help` → prints usage and options including `--mode {closure,audit}`, `--phase {entry,exit}`, and `--disposition` (shows the rejection path — closure mode blocks any live non-terminal gate or contradictory state per CAP-PP-013-05/06).

### Preservation

- Merges: every YAML merge preserved local D-prefix header and body while adding only the one release line (`# Version: 3.38.0`).
- identity.json: local fields `name`, `north_star`, `created` preserved; only `version` field updated to `3.38.0` as the release line change.
- health_check.py: release and base are byte-identical; no release-line edits apply; the 150 local lines were preserved unchanged.
- No release byte written over by edit; placed files were never touched.

### Limitations

- In-session `git hash-object` tool calls were denied after an initial batch of five succeeded; blob ids for the merged/updated files and for `test_wave_repairs.py` and `scripts/health_check.py` were not recorded. The underlying bytes are preserved in the commit; the filing gap is in this document, not in the tree.
- `git hash-object` on AGENTS.md was also denied; the principal-written bytes are unchanged.

### Rollback reference

- Pre-migration HEAD: e91e3a2337caf453f5f90112855ba68ae16fced4

Terminal: BEHAVIOUR_VERIFIED
