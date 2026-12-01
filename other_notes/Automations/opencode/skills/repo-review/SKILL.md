---
name: repo-review
description: Risk-ranked reading guide for a human reviewing code - where to look first, what to read carefully, what to skip. Use when the user asks to skim a change, "walk me through" it, "where should I look", wants a repo map, asks "what changed and what matters", or wants a short capped list of things to check with a personal verification path. Not a verdict and not a fix pass. For a multi-judge quality verdict use the critique skill; for a findings-only review of a diff use /validate (the review subagent).
---

# Repo Review

A reading guide for a human reviewer - not a verdict, not a rewrite. It answers: what do I need to read, in what order, and what do I check in each spot.

Three review tools, three jobs - do not duplicate them:

- `critique` skill: multi-judge quality verdict on completed work.
- `review` subagent (via `/validate`): findings-only review of a diff, report-only.
- `repo-review` (this skill): a capped guide for the human - where the risk is, what to read, what to verify personally.

## Ground rules

- Read the repo's `AGENTS.md` first (and `plan.md`, `notes/ADR/` if present). Project rules override this skill.
- Read-only. Never edit, reformat, or comment on files. If asked to fix something, say so and stop.
- Cite `path:line` for every claim.
- Never emit an unranked file list. Rank or stay silent.
- If scope or depth is ambiguous, ask exactly one question with 2-3 options, then proceed.

## Mode selection

Depth: `skim` (guide only) vs `audit` (capped findings plus the guide). Infer from phrasing: "skim", "walk me through", "where do I look", "what changed" -> skim; "what's wrong", "find problems", "audit" -> audit.

Scope: `changes` (default; uncommitted work plus the current branch vs the merge base, or an explicit ref like `main..HEAD`) or `repo` (only when explicitly asked).

## Steps

1. Load context. In changes scope: `git status --short` (staged, unstaged and untracked in one pass), `git diff --cached --stat`, `git diff --stat`, then `git diff --stat <base>...HEAD` for branch work, then the diffs themselves.

   Untracked files matter: read every `??` path in full. New files are where the important changes usually are, and they appear in no diff.

   Resolve `<base>` with the first that works: an explicit ref the user gave, `git symbolic-ref --short refs/remotes/origin/HEAD`, `origin/main`, `origin/master`, `main`, `master`. If none resolve, ask for a base. Do not guess and do not fall back to `HEAD` silently - a repo with no remote has no `origin/HEAD`, and a bad base either fails or silently compares nothing.

   If the resolved base is `HEAD` itself (common on a local-only repo, where the chain lands on your own branch), there is no branch work to compare. Say so in one line and rely on the working-tree changes rather than presenting an empty diff as "nothing changed".

   In repo scope: layout, entry points, dependency direction, test setup.
2. Blast radius (changes scope). Grep for callers of every changed symbol; find tests that exercise changed modules; note config, schema, migration and lockfile changes. This is where subtle breakage hides.
3. Rank risks, fixed order:
   1. Broken data or contracts (schema, shape, serialisation, API, migrations)
   2. Correctness in the core path
   3. Edge-case logic
   4. Unnecessary complexity
   5. Style
   Tie-break within a tier: higher blast radius first; on equal blast radius, the item on the default execution path wins.
4. Emit the matching output format.

## skim output (one screen or less)

- **What this is** - 2-3 lines.
- **Read first** - 3-7 entries, `path:line` plus one line on why.
- **Read these hunks carefully** - 1-2 entries, `path:line-range`, what to check in each.
- **Skip safely** - the mechanical or noisy changes.

No findings, no severities. A map, not a verdict.

## audit output (findings first, then the path)

Findings, ordered by the ranking rule in Step 3, **hard cap 8**. When the list reaches 8, stop listing findings and record the remainder as a single coverage note ("plus N further tier>=2 items not listed"). Fewer is fine; an empty list is a valid result - say "no findings" plainly. One line each:

`[high|med|low] path:line - impact in one line. Fix: one line.`

- high = wrong behavior or broken contract in the core path
- med = edge-case defect or real complexity tax
- low = everything else worth mentioning; omit style unless asked

Then the reading path: 3-7 hunks, each `path:line-range` plus one line on what to check in it.

Always end with coverage: what was not read and why (skipped files, unrun tests, generated code).
