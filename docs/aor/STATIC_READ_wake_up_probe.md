# NOT EXECUTED: wake_up.py read and execution surfaces

Run: ODR-R004. Observed clock: `2026-11-12 01:18:48 PST -0800` (`date`). This is static source inspection, not wake-up output. Neither `scripts/wake_up.py`, its skill, its validator, nor any probe or test was run.

Source fingerprint from `shasum -a 256 scripts/wake_up.py`:

```text
a4e5df688c43952ba2e8486e69391eb468af2cbde7bb0041873466d2bc6844cc  scripts/wake_up.py
```

`docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md:82` and `:164` record the unexecuted wake-up smoke probe. This inventory supplies the missing read-scope information without converting that probe into a pass. The current execution hold is also consistent with `.aget/evolution/L008_v335_v336_migration_reachability.md:60-65`: an attended owner session must authorize the actual read scope.

## Classification and limits

**In-copy** means a path constructed beneath this copy's root for a root-local invocation. **Outside** means outside that root, an external service/process, or an unconstrained runtime-selected target. These are source-derived scopes, not measurements of resolved targets. A symlink, a different working directory, or `--dir` can move a nominally in-copy access outside. The script does not enforce a containment boundary. Every in-copy entry is therefore conditional on resolving beneath this root; redirected variants are separately classified Outside below.

File existence checks and directory metadata checks count as surfaces even when no contents are opened. Conditional and dormant surfaces remain listed. No session-note contents, fleet-state contents, external source, executable configuration, credential, or personal-portfolio content was read for this inventory.

## Direct filesystem surfaces

All citations in this table refer to `scripts/wake_up.py`.

| Surface | Class | Operation and reachability | Source lines |
|---|---|---|---|
| Current directory, then `.aget/` at each root candidate | In-copy for the initial root-local candidate | `Path.cwd()`; `.is_dir()` determines the root; at most four candidates, returning at the first match | 86-100; invoked at 659 |
| Ancestor candidates beyond this copy; caller-selected root | Outside | Root search can ascend three parents. `--dir` resolves a caller-supplied path instead of using the current directory; no boundary check | 88-98, 621-624, 659 |
| `scripts/wake_up.py`, its parent, and expected `scripts/wake_up.py` under the discovered root | In-copy for the ordinary local installation | `--verify` resolves the running script and expected location, performs the same root search, compares paths, and returns before normal data collection | 640-653 |
| Resolved script/expected locations outside this root, including redirected `--verify` targets | Outside | `resolve()` follows filesystem resolution; root discovery is not restricted to this copy | 89, 93-98, 642-646 |
| `.aget/version.json` | In-copy | Always passed to the JSON loader during normal data collection: existence check, open, JSON read; missing/invalid input falls back | 103-111, 350-360 |
| `.aget/identity.json` | In-copy | Always loaded in the same way; identity/north-star data enter output even though display options can hide some fields | 103-111, 362-373 |
| `.aget/`, `governance/`, `sessions/`, `planning/` | In-copy | Required/optional `.is_dir()` checks. These run regardless of `show_structure`; no directory listing here | 375-392 |
| `.aget/config.json` | In-copy | Always passed to JSON loader; its `wake_up` mapping overrides defaults | 103-111, 394-400 |
| `sessions/` and top-level Markdown entries whose names case-fold to prefix `session_` | In-copy; held content surface | When `show_pending_work` is true: directory check, nonrecursive `glob('*.md')`, name filter, and `stat().st_mtime` for every candidate before selecting the newest | 280-305, 410-412 |
| Newest selected session note | In-copy; held content surface | Entire file read as UTF-8, then `## Pending Work` parsed in memory. The ten-item default limits returned items, not bytes read. A relative-path fallback can expose a nonrelative source string | 308-337 |
| `.aget/skill_reliance_manifest.yaml` | In-copy | Existence check in every normal collection; its presence gates validator execution | 420-425 |
| `scripts/check_skill_reliance_manifest.py` | In-copy | Existence check only if the preceding manifest check succeeds, then passed to a Python subprocess | 423-429 |
| `scripts/wake_up_ext.py` | In-copy | Existence check after data collection; if present, load/import the file and call `post_wake(data)` if available | 441-469, 681-682 |
| Any additional hook-selected files/directories | Outside: unconstrained | Executing an extension is arbitrary Python; the additive-only contract is prose, not a filesystem or subprocess sandbox | 445-461 |
| `.aget/fleet/FLEET_STATE.yaml` | In-copy; explicitly held content surface | Helper checks existence, optionally imports YAML, then opens/parses this file. This helper has no direct call in `main` or `get_wake_data`; its docstring identifies extension use | 216-245, 341-438, 675-682 |
| Any redirected/symlinked version, identity, config, structure, session, manifest, validator, extension, or fleet-state target | Outside | The named operations follow ordinary path semantics; there is no explicit confinement check | 89, 103-109, 293-314, 351-396, 423-461, 236-245 |

The fleet helper counts `status == 'active'` records in the loaded YAML mapping (`scripts/wake_up.py:249-260`). Despite the `filesystem_count` label, it does not enumerate agent folders. This inventory does not inspect the registry or infer its contents.

## Subprocess and network surfaces

| Surface | Class | Exact operation or scope | Source |
|---|---|---|---|
| Git executable | Outside: executable resolved by runtime search | `git rev-parse --abbrev-ref HEAD`, captured stdout/stderr, five-second timeout, working directory set to the chosen root | `scripts/wake_up.py:123-129` |
| Git executable | Outside: executable resolved by runtime search | `git status --porcelain`, captured stdout/stderr, five-second timeout, same working directory; returned paths are included in the wake data | `scripts/wake_up.py:131-145` |
| Repository/worktree surfaces consulted by those Git commands | In-copy for ordinary root-local Git metadata, index and worktree | Git is called when `show_git_status` is true; its implementation decides the actual reads. The wrapper does not restrict that read set | `scripts/wake_up.py:124-135`, `:402-404` |
| Git runtime/configuration, redirected metadata, and configured helpers | Outside: not bounded by the wrapper | Inherited process environment and Git configuration can select external state or helpers. These are dependency surfaces, not a claim that a particular extra process ran; no Git configuration was read | `scripts/wake_up.py:124-135` |
| Release API CLI executable and its runtime/configuration/credentials | Outside | `gh api` against the public framework's latest-release endpoint, with query `.tag_name`; inherited working directory/environment; captured output; stdin disconnected | `scripts/wake_up.py:179-213`, especially `:197-202` |
| Public latest-release API request | Outside: network | The preceding command can contact a remote service. Up to two attempts, each with the configured timeout (default five seconds). Failure becomes `unknown`; a per-attempt timeout does not make total latency five seconds | `scripts/wake_up.py:77-78`, `:197-213`, `:414-418` |
| Python executable and reliance validator | Outside executable; In-copy script target | `[sys.executable, str(validator)]`, captured output, fifteen-second timeout, working directory chosen root. No wake display toggle disables this branch; both files' existence is the gate | `scripts/wake_up.py:420-436` |
| Loaded extension code | In-copy module target; Outside for unbounded effects | `spec.loader.exec_module(module)` can perform top-level work before any hook check; `module.post_wake(data)` then runs if present | `scripts/wake_up.py:455-467` |

The release endpoint is described by scope rather than reproducing an account identifier. Its exact argument is available at the cited local source lines. No network command was executed. Git status and branch calls have no explicit network request in this wrapper; the release API is its explicit network leg. Hook and dependency effects are not constrained by that statement.

## Reliance validator's conditional downstream surfaces

`ls` found the validator, but not the reliance manifest, extension file, or config file. These were path checks only. Under that observed file state, the wake-up validator branch and extension body would not run. The absent config means normal collection would use the defaults in `scripts/wake_up.py:68-79`, including Git, pending-work, calendar and release-currency collection. This is a source prediction, not a runtime result.

The local companion `scripts/check_skill_reliance_manifest.py` was read as text. Its reachable surfaces are included because adding the manifest would activate them:

| Surface | Class | Operation | Companion lines |
|---|---|---|---|
| Its own script location and derived root | In-copy for the local script | Resolve script location, then derive root | 24 |
| `.aget/skill_reliance_manifest.yaml` | In-copy | Existence check, then YAML open/read if present | 25, 42-45, 54-58 |
| `.claude/skills/` and its immediate child directories | In-copy | Existence check, `iterdir()`, `.is_dir()` for each child; does not read each skill's contents | 26, 62 |
| Three candidate authoritative archetype indexes | Outside | Sibling-layout candidates and a user-scope fallback; candidate existence selection occurs at module import, before manifest validation. Exact outside paths are intentionally not reproduced or inspected | 31-37 |
| Selected authoritative archetype index | Outside | Further existence check; YAML open/read and compare `universal_skills` if reachable | 42-45, 77-97 |
| Optional YAML package and Python dependencies | Outside: runtime import locations not confined to the copy | YAML imported when `_load_yaml` runs; no validator-defined network request or additional subprocess appears in its source | 19-22, 42-45, 126-142 |

## Interpreter, output and non-file inputs

- **Outside, runtime-selected:** Python's interpreter, standard library and import search locations supply the imports in `scripts/wake_up.py:39-48`; the optional YAML import is at `:240`. Import machinery may consult or create bytecode caches for loaded modules (`:456-458`). Exact runtime files and cache behaviour are environment-dependent and were not enumerated or exercised. There is no explicit application file-write call in `wake_up.py`; importing and launching dependencies prevents treating the whole operation as guaranteed write-free.
- **Outside, inherited process context:** command arguments, executable search, subprocess environment and standard streams govern execution (`scripts/wake_up.py:124-135`, `:197-202`, `:428-429`, `:613-638`). No custom environment restriction is passed. These sources were not inspected.
- **Outside, process output destinations:** normal output goes to stdout, diagnostics/warnings to stderr (`scripts/wake_up.py:58-61`, `:466-467`, `:662-670`, `:687-695`). Redirection targets are selected by the caller; the script opens none itself. JSON formatting occurs after collection and after the hook, so `--json` is not a read-scope switch (`:675-691`).
- **Outside, host clock:** elapsed-time and local calendar reads use `time.time()` / `datetime.now()` (`scripts/wake_up.py:55-61`, `:148-176`, `:344`, `:694`). Calendar awareness reads config and the clock; it has no calendar-service API call.
- **In-copy output only, no new reads:** `format_human_output` formats previously collected data (`scripts/wake_up.py:472-589`). It can display identity, changed filenames, pending-work text and extension output. Display toggles do not undo data already read. Argument parsing handles help/version before normal collection (`:596-638`); this run did not execute those paths either.

## Disposition

**Static inventory complete; wake-up behaviour remains NOT EXECUTED.** Root-local invocation alone is insufficient for this run's holds: default collection would read another session note and attempt a network request, and conditional branches can cross the copy boundary. No session or registry contents were opened to refine the prediction.

Deferred: an actual wake-up measurement and any claim about runtime-resolved dependency paths or effects. Cause: the run holds scripts, network, other-session contents and outside sources. Controller: the owner Aget's later session. Unblock condition: that session authorizes the actual collection/dependency scope or separately authorizes a design change that constrains it. Re-check when the owner reviews this inventory, before executing the smoke probe. Neither an inferred clean wake-up nor an empty pending-work list is reported here.
