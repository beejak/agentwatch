# Design: Make the WatchTower observability paper pop

**Date:** 2026-06-15
**Artifact:** `paper/observability.tex` (IEEEtran conference, ~6pp) → `paper/observability.pdf`
**Goal (all four axes):** reviewer-proof rigor **and** public/recruiting visual punch **and**
memorable narrative **and** finished portfolio polish.
**Scope decision:** full menu — all nine levers, including the paid corpus scale-up (#6).

## Context

The paper is already complete and rigorous: clear thesis (an agent's self-report is not ground
truth), held-out synthetic eval (n=269) with bootstrap CIs, real DeepSeek/mitmproxy traffic
(n=120), an operating-envelope sweep, capability comparison, overhead table, and an honest
limitations section. A prior "make it pop" pass (commit `7a44414`) added the overhead/comparison/
case-study tables and richer graphs.

This design pushes further across every axis. Grounding facts confirmed in the repo:

- `eval/harness.py` — held-out splits, bootstrap CIs (B=2000, seed=1729), corpus-swap via
  `corpus_path`. B1 baseline is **already an empirical run** (`any span status==error`), B2 =
  naive cost threshold.
- `eval/results/traces_v0.1_test.json` — SC2 confusion matrix present: tp=73, fp=13, fn=12,
  tn=171 (recall 0.859, CI [0.779, 0.933]); SC3 perfect. **Error analysis needs no rerun.**
- `eval/sweep.py` → `sweep_v0.1.json` keys: `sc2_loop_curve`, `sc2_cost_curve`,
  `sc3_delta_curve`, `sc1_attribution`. Basis for ROC/threshold work.
- `eval/capture/llm_capture.py` — scale via `WT_CAPTURE_N` (default 12; current corpus used
  40/class → n=120). Needs `LLM_API_KEY` (DeepSeek, cheap). **Not currently in env.**
- Build: `paper/Makefile` (tectonic preferred → pikepdf linearize for GitHub render; pdflatex
  fallback). Inline `thebibliography`, no bibtex pass.

## The nine levers

### Tier 1 — biggest pop-per-effort

**1. Hero figure: "two views of one trace"** *(visual + narrative; LaTeX only)*
Replace the text case-study table (Fig. `casestudy`) with a real side-by-side visual:
- **Left:** a green LangSmith/Langfuse-style dashboard — every span `status=ok`, looks healthy,
  no alert.
- **Right:** the WatchTower forensic alert on the *same* three traces — SC1 (`worker-b`,
  Conflicting Parallel Outputs), SC2 (`infinite_retry_loop`, 12 spans, no errors), SC3
  (reported 1, host saw 3, Δ=2, high).
Built in tikz so it stays vector/reproducible. This becomes the paper's emotional core and the
single shareable image. Numbers stay verbatim from `examples/sample_output.json`.
**Acceptance:** figure compiles; left looks plausibly "healthy," right shows all three signals;
caption ties it to the H3 thesis.

**2. De-strawman the baseline** *(rigor; reframe + optional real-tool pass)*
"0% by construction" reads as a setup. B1 is already empirical — reframe precisely as "the
faithful upper bound of *any* monitor that consumes only the self-report, run on the same
held-out corpus." Add one sentence making explicit it is a *measured* 0, not an assumed one.
*Optional stretch:* run an actual LangSmith/Langfuse-style output monitor over the corpus and
report its measured 0 as a named row, removing any "strawman" angle entirely.
**Acceptance:** Evaluation text states B1 is a measured baseline on the same data; no claim rests
on "by construction" alone.

**3. Ablation table** *(rigor; small harness code + cheap rerun)*
SC2 fires on cost ∧ loop ∧ entropy. Add an ablation that reports SC2 recall/FPR with each
detector removed (−cost, −loop, −entropy) on the held-out split. Proves no single detector
carries the result and shows complementarity (cost misses loops; loops/entropy miss cost burn).
**How:** extend `eval/harness.py` with an ablation mode writing `eval/results/ablation_v0.1.json`;
new table in the Evaluation section.
**Acceptance:** ablation JSON regenerates via a Make target; table shows recall drop per removed
detector.

### Tier 2 — rigor depth + a real curve

**4. ROC / threshold-sensitivity** *(rigor + visual; sweep code + cheap rerun)*
Answer "did you hand-fit loop≥10 and \$0.12?" Sweep each SC2 threshold across a range and plot a
ROC (or recall-vs-FPR) curve, marking the chosen operating point. Stronger than the current
step-function envelope plots (which stay as the "where it falls off" companion).
**How:** extend `eval/sweep.py` to emit threshold sweeps → `sweep_v0.1.json` (or a sibling); new
pgfplots ROC figure.
**Acceptance:** curve shows the chosen point is not a knife-edge; regenerates from a Make target.

**5. SC2 error analysis — the 0.86 misses** *(rigor; analysis, no rerun)*
Characterize the 12 FN / 13 FP from the existing confusion matrix: which silent failures are
missed (short loops below threshold, borderline cost) and what false-positives look like
(costly-but-correct work). Turns the headline weakness into a *named, bounded* limitation.
**How:** short paragraph + reference to the envelope; optionally a tiny confusion-matrix inset.
**Acceptance:** Evaluation/Discussion explains the miss profile concretely, tied to the envelope.

**6. Scale the real LLM corpus past n=120** *(rigor; PAID long pole)*
Biggest single credibility lever (outline §9). Re-run live DeepSeek/mitmproxy capture at higher
scale (target **n≈300, 100/class**) into a new frozen corpus `captured_llm_v0.2.jsonl`; re-run
the harness; update Table `llm` + abstract n. Keep n=120 results reproducible/tagged.
**Prerequisite (user-supplied):** `LLM_API_KEY` for DeepSeek in env or `.env`; cost is small but
nonzero. Capture command: `WT_CAPTURE_N=100 make capture-tier1-llm`.
**Acceptance:** new corpus frozen + committed; results JSON regenerated; paper n updated; old
corpus preserved. **Go/no-go after Tier 1 lands** (build is gated on the user's key).

### Tier 3 — narrative + polish

**7. Restore the dollar hook** *(narrative)*
The outline's dramatic "150 green spans, ~\$47k burned" anecdote got softened to \$0.12 in the
intro. Restore a concrete, *defensible* cost figure as the opening hook (frame as illustrative /
scaled, not measured, to stay honest). Keeps the \$0.12 envelope boundary where it belongs.
**Acceptance:** intro opens with a concrete cost number; honesty preserved (illustrative labeled).

**8. Abstract + intro lead punch-up** *(narrative)*
Lead harder with the one-line thesis; tighten the abstract's first two sentences so the hook
lands before the method detail.
**Acceptance:** abstract leads with the thesis; no lost technical content.

**9. Design polish** *(visual)*
Consistent figure color palette across the recall bars, ROC, envelope, and pipeline; a
"results-at-a-glance" summary (small highlighted box or bolded headline numbers); uniform
font sizes/spacing in tables.
**Acceptance:** figures share a palette; key numbers are visually findable on a skim.

## Ordering / dependencies

1. **Tier 1 first** (#1 hero figure, #2 baseline reframe, #3 ablation) — highest pop-per-effort;
   only #3 needs a cheap rerun.
2. **Tier 2** (#4 ROC, #5 error analysis) — #5 is pure prose on existing data; #4 needs a sweep
   rerun.
3. **Tier 3 narrative/polish** (#7, #8, #9) — LaTeX only, fold in alongside.
4. **#6 corpus scale-up** — go/no-go after Tier 1, gated on the user providing `LLM_API_KEY`.
   The user runs the capture (interactive, their key); we wire params, freeze, and re-table.

Every code rerun is reproducible via a Make target so the artifact-availability claims stay true.
Rebuild the PDF via `make -C paper` (tectonic + pikepdf linearize) so GitHub renders it.

## Out of scope

- Enforcement / firewall content (Paper 2, separate repo).
- Restructuring the paper's section order or core claims — these are additive improvements.
- New detectors or system features — paper-side + eval-side only.

## Risks / honesty guards

- **#7 dollar hook** must be labeled illustrative/scaled, never presented as a measured result
  (per LESSONS_LEARNED: explicit "real vs realistic," disclosed limitations = credibility).
- **#6** absolute numbers may shift at higher n; the robust claim remains the *structural
  baseline gap*, not the point estimate. Preserve the n=120 corpus; tag the evidence commit.
- **#3/#4 reruns** must regenerate frozen artifacts deterministically (fixed seeds); strip
  volatile fields (`generated_at`) or the tree dirties on every run (LESSONS_LEARNED §3).
