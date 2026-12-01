---
name: notebook-to-html
description: >
  Convert a Jupyter analysis notebook into a shareable single-file HTML report
  whose numbers are verifiable. Use when the user asks to turn an analysis
  notebook into an HTML page, to make a portable readout of notebook results,
  or to set up a reproducible notebook-to-HTML pipeline. Report builder only:
  notebook-authoring rules live in the jupyter-notebook skill.
compatibility: opencode
---

# Notebook to Shareable HTML Report

Build a one-command script (e.g. `scripts/build_<topic>_report.py`) that turns
an analysis notebook plus its source data into a single self-contained HTML
file. The script must keep working when the notebook is edited: recompute,
never re-paste.

## 1. Recompute, never paste

- The builder imports the repo's own analysis modules and regenerates every
  table and chart from source data. Notebook cell outputs are never an input.
- Headline figures (KPIs) are computed in code (`{aligned}`, `{lift}` style
  format fields), never typed into the template by hand.
- Numbers in prose template blocks (`tldr` lines) are interpolated from
  recomputed values, not hardcoded.

## 2. Notebook contract (the builder depends on this)

Every section ends with takeaways labeled by figure:

- `### Takeaway (table)` goes under the table.
- `### Takeaway (chart)` goes under the chart.
- Table-only sections use a single unlabeled `### Takeaway`.

Placement is strictly label-driven. The builder raises `SystemExit` (and
writes no file) on any violation: mixed labeled/unlabeled notes, a missing
`(table)` or `(chart)` note, or an unlabeled multi-note section. Never guess
positionally: inserted cells shift every later index and silently break
index-based builds.

## 3. Single-file build

- Top-N tables (`--top-n`, default 10) with a show-all toggle; tables render
  fully without JS.
- Charts via a CDN library (no new Python dependency). Chart data constants
  must be defined BEFORE the plot calls in the same script tag. Charts get a
  plain-text fallback if the CDN is unreachable.
- When generating HTML with `str.format`, double every literal brace in
  CSS/JS: single braces are consumed as format fields and corrupt the page.
- Shorten pseudonymous row IDs (show first 8 chars) in shareable outputs.
- Edit `.ipynb` files with a JSON round-trip script (fresh unique cell ids,
  `indent=1`), then validate with `nbformat.validate`: text patches corrupt
  notebook JSON.

## 4. Takeaways and terms

- Give every table and chart its own closing note; never merge table and
  chart notes into one cell.
- Restate what the compared terms mean at each figure (bucket names,
  windows, units): a definition in the intro does not carry to the figures
  a recipient actually reads.

### Reading guides: state what each figure shows and what it does not

- Under every table, say what one cell means (grain: one row per loan,
  per repayment, per cohort-month) and what must NOT be inferred. Pivot
  cells are independent group rates: rows and columns do not sum to 1.0
  unless the table is a distribution. Write that out every time.
- Under every chart, name each series and axis in words ("blue = loans
  due within 2 days of payday"), including the edge cases to ignore
  and why.
- Never assume the reader knows the grain. If one table counts
  installments while another counts loans, say so on both.

## 5. KPI record and verification

- The notebook holds a "How the headline numbers are computed" record: one
  row per headline metric with numerator, denominator, and definition
  (generated from recomputed values at insert time, never hand-typed).
- The builder parses that record and compares every number against
  recomputation (rates within rounding tolerance, counts exact). Any
  mismatch fails the build.
- Coverage-check the readout prose: every percentage and large count in
  takeaways and readout must match the recomputed pool. Correct stale
  figures in the notebook (e.g. a count that changed after deduplication,
  a share quoted at the wrong grain) instead of working around them.

## 6. Readability

- Favor bullets and numbered lists over walls of text in readouts. The
  renderer must support `1.` ordered lists as well as `- ` bullets.
- Keep template typography ASCII: no em dashes, no `+/-` alternatives to
  `+/-`, straight quotes. One-line `tl;dr` per section, grounded in the
  recomputed numbers.

## 7. Verify before sharing

1. Rebuild from a clean state; the build must pass with no warnings.
2. Assert placement order in the output HTML: every note appears after its
   figure's anchor, glossary exactly once, no placement markers leak.
3. Negative-test the guards: an unlabeled takeaway and a tampered KPI
   number must each abort the build with no output file written.
4. Re-run the notebook top-to-bottom from a clean kernel.
