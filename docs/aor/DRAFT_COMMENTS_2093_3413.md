# POSTED 2026-12-21 with the owner's approval

- `gmelli/aget-aget#2093`, comment 7933176805
- `gmelli/aget-aget#3413`, comment 7933177176

Two edits were made at posting: the commit reference names its repository, and the second comment opens with
"One reason batch sessions could not run the check", because some receipts say only that scripts were out of scope.

## 1. For `gmelli/aget-aget#2093` (hook can lock a session)

> **public-OpenAI-DeepResearch-aget is fixed, with a live before/after test (2026-12-21, Claude Code 2.1.354).**
>
> Commit gmelli/public-OpenAI-DeepResearch-aget@1129447 roots the command at `$CLAUDE_PROJECT_DIR`. Both versions were run in throwaway clones as real
> headless sessions with three prompts: `cd docs`, `pwd`, then a `note friction:` prompt.
>
> | Hook command | Prompt 2 | Prompt 3 | Captured |
> |---|---|---|:-:|
> | `python3 scripts/capture_friction.py` | blocked by hook | blocked by hook | 0 |
> | `python3 "$CLAUDE_PROJECT_DIR/scripts/capture_friction.py"` | ran | ran | 1 |
>
> One limit remains, related to the 2026-09-19 comment on subfolder launches. A session *started* in `docs/` does
> not load the root `.claude/settings.json`, so this hook is not registered. Nothing is blocked and nothing is
> captured, with no warning.

## 2. For `gmelli/aget-aget#3413` (canonical-only matches)

> **One reason batch sessions could not run the check (proposal 3).** `study_topic.py` reads outside the receiver's copy
> before it parses its arguments: canonical resolution runs even for `--help`. It also always searches the recent
> inbox, and no argument turns that off. A session limited to its own copy therefore cannot run it. If the check
> joins the migration kit, parse arguments first and add a local-only mode that skips canonical and inbox reads.
> Rechecked at v3.39.1. Substrate: public-OpenAI-DeepResearch-aget:L008.
