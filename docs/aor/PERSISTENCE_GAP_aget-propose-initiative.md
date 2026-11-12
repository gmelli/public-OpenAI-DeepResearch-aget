# aget-propose-initiative persistence gap: historical omission, locally repaired

Run: ODR-R004. Observed clock: `2026-11-12 01:20:35 PST -0800` (`date`). Static local Git and file review only. The named skill was not invoked, edited, staged, or committed by this run.

## Historical claim and current result

`docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md:220-222` records the skill as protected, untracked and omitted from that migration session's staging, so a push of that migration would not carry it. That statement describes the receipt's event. **The current local copy no longer has an untracked skill at the named path.**

Command executed:

```text
git ls-files -- .claude/skills/aget-propose-initiative/SKILL.md
```

Actual stdout (one line; exit 0):

```text
.claude/skills/aget-propose-initiative/SKILL.md
```

Index detail from `git ls-files --stage -- .claude/skills/aget-propose-initiative/SKILL.md` (exit 0):

```text
100644 1fbe8a249aa7ccc306d65d5920934a2b54e482ba 0	.claude/skills/aget-propose-initiative/SKILL.md
```

This is a normal tracked stage-0 file. `git diff HEAD -- .claude/skills/aget-propose-initiative/SKILL.md` returned no output (exit 0), so this is not merely a newly staged addition awaiting a commit.

## Local persistence repair already in history

The path-scoped local log reports this commit:

```text
dc126fb48ea7e849fb57c5080f27015bbc0806bc
v3.36.0: add the aget-propose-initiative skill the batch placed (not staged by the migration session)
```

`git show --stat --oneline dc126fb48ea7e849fb57c5080f27015bbc0806bc -- .claude/skills/aget-propose-initiative/SKILL.md` confirms that the commit adds the named skill. It is present in the history of this run's starting HEAD, `c5db9068c9c70fcf4b9c3869c92dbc896ac8f244`. The premise supplied to this run was therefore stale for current local persistence; no repair to skill bytes or tracking is needed to establish the observed local state.

The persistence distinction is the one at `.aget/evolution/L006_migration_closure_leaves_no_kb_surface.md:205`: file delivery and committed persistence are separate checks. That line's historical PASS is not evidence for today's path; the path-scoped index, diff and history above supply today's evidence. The same lesson distinguishes local commits from landed remote history at `:208-220`. No remote state was read here.

## Ignore scope examined

Scope examined: **this copy's repository-level ignore rules**, all 45 lines, read as text. None matches the named skill or one of its parent directories. Rule identities are described only by scope; no ignore-rule location or pattern is reproduced.

**not matched in this copy; global rule not consulted**

No `git check-ignore`, global ignore inspection, local-exclude inspection, configuration lookup, or outside-copy ignore read was performed. This does not identify which rule affected the earlier migration, nor establish that such a rule still exists. Tracking is directly observed and is independent of reconstructing the historical ignore cause. No ignore rule was changed or bypassed.

## What a push would carry or omit

At the receipt's recorded migration event, the untracked file was outside that commit, so pushing that commit alone would omit it (`docs/V335_RECEIVER_RECEIPT_public-OpenAI-DeepResearch-aget.md:222`).

For the **current local history**, a supervisor push that carries this HEAD and its ancestors would carry the already committed skill through `dc126fb48ea7e849fb57c5080f27015bbc0806bc`; it would not omit this named file on the receipt's stated untracked-file ground. Pushing an older history that excludes the addition would still omit it. Nothing here asserts that a push occurred or that any remote already contains the addition. Push authority and remote confirmation remain with the supervisor.

## Protected-file evidence and decision owed

The same SHA-256 was observed before and after the path-scoped review:

```text
04cb7cde138e468510b0159395b0ff27efb7e3cf6eedc267a9d3db8756c9108d  .claude/skills/aget-propose-initiative/SKILL.md
```

`git status --short -- .claude/skills/aget-propose-initiative/SKILL.md` returned no output (exit 0). The skill is untouched by this run; this document is the only path staged and committed for job 3.

Decision owed, D1: the owner Aget's later session should disposition the receipt's historical persistence concern against this existing local repair and coordinate any remote confirmation with the supervisor. Lean: mark the named file's **local persistence gap resolved by the existing commit**, retain the historical receipt unchanged, and keep remote persistence unclaimed until the supervisor confirms it. The single decision question is bundled in `docs/aor/ODR-R004/RECORD_ODR-R004.md`; no question or message was sent.

Deferred: owner review and any supervisor-controlled push/remote confirmation. Reason: review belongs to a later owner session and this run holds network/push. Unblock condition: owner review of the committed evidence and the supervisor's separately authorized push or confirmation. Controllers: owner Aget for disposition; supervisor for remote persistence. Re-check at that later review, before treating the receipt's old omission as still live or claiming the addition landed.
