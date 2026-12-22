---
name: opencode-go-pricing
description: Fetch the live opencode Go docs page (https://opencode.ai/docs/go/) and render a joined table of model name, usage allowance in USD, requests per 5 hours/week/month, and data retention, plus a weighted top-10 model ranking. Use ONLY when the user asks about opencode Go pricing, opencode Go model usage limits, model request quotas, data retention for Go models, or the best-value Go models.
---

# opencode-go-pricing

The user wants a live, joined view of three tables on the
[opencode Go docs page](https://opencode.ai/docs/go/):

- **Pricing** — carries the per-model USD allowance per $10/month
  subscription. Current column name is `Monthly limit` (renamed from
  `Usage`). A higher number means more usage per dollar — the $15 tier
  (Grok 4.6, Kimi K3, GLM-5.3, Qwen3.8 Max, DeepSeek V4 Pro) is the
  expensive tier; the $60 tier is roughly 4x more generous.
- **Requests per period** — carries `requests per 5 hour / week / month`.
- **Privacy** — carries `Data retention`.

All three join on the model column, but the page has three gotchas that have
to be handled every fetch:

1. **Tiered pricing rows are duplicated.** Several models appear twice in
   the pricing table: `Grok 4.6 (≤ 200K tokens)` and `Grok 4.6 (> 200K
   tokens)`, `GPT 5.6 Luna` (≤/>272K), `Qwen3.7 Plus` and `Qwen3.6 Plus`
   (≤/>256K), and `DeepSeek V4 Pro / V4 Flash / V4 Flash Vision Exp`
   (Off-Peak / Peak). Their value column is identical across both tiers,
   so collapsing to one row per model is safe.
2. **MiMo name spacing differs across tables.** Pricing writes `MiMo V2.5`
   and `MiMo V2.5 Pro`; the other two tables write `MiMo-V2.5` and
   `MiMo-V2.5-Pro`. Naive joins will silently drop MiMo on both sides —
   and MiMo has the highest request counts on the page, so this is not a
   corner case.
3. **Promo markup carries struck-through old values.** A promoted model
   renders `<del>$15</del> <strong>$60</strong>` plus a `4x · Ends Sep 20`
   note (and `<del>6,500</del><br><strong>26,000</strong>` in the requests
   table). All digit parsing is regex-driven and takes the last (bold,
   current) value: usage extracts every `$` amount (commas and decimals
   included), counts extract every number (commas and k/M/B suffixes
   included), and model names have any promo suffix stripped before
   joining. Cells with no parseable digits yield `N/A`, never a crash.

**Column-rename resilience.** Each target column is resolved in passes,
first success wins: a header alias match against a list of known names
(so past renames like `Usage` → `Monthly limit` keep working), then a
value-pattern signature match over data cells (`-`/`N/A` placeholders
ignored). The pricing monthly-limit pattern `\$\d+(?![\d.])` matches a
whole-dollar amount anywhere in the cell while excluding per-token rates
(`$0.15`); known price columns (`Input`, `Output`, ...) are excluded
outright, and any remaining tie breaks by lowest cardinality (tiered
limits repeat; prices vary). The request windows are indistinguishable
by pattern, so their fallback is structural: the unique column
assignment satisfying 5h <= week <= month on every complete row (the
20%/50%/100% sizing relationship). Retention falls back to a
days-or-ZDR pattern. Tables are located by header hints first, then by
column signature. Integral floats render without decimals. Every
fallback prints a stderr warning naming what it found so it can be
promoted into the alias or hint lists; total failure still raises
instead of guessing.

## Weighted top-10 ranking

The script also prints a `Top 10 weighted ranking` table. It uses two
benchmarks from two sources, both stored in `scripts/benchmarks.json`
(a local snapshot with an `as_of` date and source URLs):

- **BenchLeader Index** (BenchLeader) and **Artificial Analysis Intelligence
  Index v5.0.2** (Artificial Analysis). Each carries 42.5% of the total
  (85% combined).
- **Requests per month** carries 8%, **usage allowance** 4%, and **data
  retention** 3%. Retention scores 0 days as 100, 30 days as 50, decaying
  linearly to 0 at 60 days; `Not ZDR` is 0 and unknown is 50.
- Every metric is normalized to the highest value in the Go table (top =
  100). A missing single benchmark is imputed at the mean normalized score
  for that benchmark. Models missing both benchmarks, or missing
  usage/request data, are excluded from the ranking.
- Models with fewer than 2,000 requests per 5 hours are penalized
  quadratically: `weighted_total = base_score * (req_5h / 2000)^2`.
  Models at or above 2,000 req/5h are not penalized.
- Each ranked model carries a `task_type` enum, stored per model in
  `scripts/benchmarks.json`: `planning` (design, decomposition, review),
  `complex_reasoning` (hard analysis, maths, research, debugging),
  `implementation` (coding, tool use, agentic edits), and `bulk_work`
  (high-volume, batch, large-context, repetitive work).

The snapshot is static on purpose: refresh `scripts/benchmarks.json` when
the benchmark leaderboards move, and keep the Go model names exactly as the
pricing table renders them. Fast variants inherit their base model's
benchmark scores; unrated models keep nulls and are excluded from the
ranking.

The helper script owns both tables deterministically:

```bash
uv run ~/.config/opencode/skills/opencode-go-pricing/scripts/fetch_go_pricing.py
```

Run it, paste both resulting markdown tables (the joined pricing table and
the top-10 weighted ranking) into your reply. Do not re-derive the join,
sort, ranking, or normalization in the prompt — that is what the script
exists to prevent. If the script reports that a table could not be located,
say so plainly and ask the user how to proceed; do not fall back to a
hand-rolled join.