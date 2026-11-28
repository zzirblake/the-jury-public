# Corrections

**Audit:** 27 September 2026 (correction `c1`). **Corrected text:** November 2026. Releases through 1.0.1 as deposited on 2026-05-29 carry the original text.

The audit first replayed the original pipeline from the inventoried inputs: expected distributions, the sampled-response validation surface and the regression comparison all reproduce the stored outputs exactly (floating-point summation only). The corrections below therefore change definitions and labels, not the computation. Several metric definitions and cell labels were wrong; correcting them withdraws or qualifies the claims in C1-C3 and C7 and updates the numbers in C4-C6. The headline negative result stands.

## Items

**C1. Minority recovery: withdrawn.** Old: minority recovery "passes 79-100% of measured cells across all 11 questions", with no broad minority-erasure pattern. Defect: the metric sorted options by share, so its "tail" set always contained the modal option and the score tracked modal recovery; it returned a constant 1.0 on binary items (all 35 measured Q9 cells). It could not detect erasure. New: per-option recovery (synthetic share over Pew share for each non-modal option with Pew share at least 0.05) finds non-modal answers at 0.80 of Pew's share or below on four questions: Q9 "Yes, believe in" 0.53, the worst of the 11, then Q4 0.73, Q1 0.74 and Q3 0.80. On Q9 the gap is erasure within demographic cells, not only a topline gap: within top-level demographic cells, 0.34 among Republicans to 0.71 among Hispanic respondents, with every measured top-level cell below 0.72.

**C2. Within-cell variance: qualified.** Old: probability-vector polling "substantially mitigates within-cell variance compression on 10 of 11 questions"; median entropy ratio 1.035 across 383 cells; synthetic within-cell distributions "as spread as" Pew's. Defect: the entropy ratio is computed on responses sampled from each juror's probability vector, so it counts a juror's own uncertainty as spread and cannot tell hedging from disagreement between simulated people. New: the statistic stands, but an entropy decomposition shows between-juror information is 4.9-19.4% of expected-distribution entropy by question (Q10 4.9%, Q5 5.9%, Q6 19.4%), and a median of 9.4% (range 1.6-21.5%) across 188 measured top-level cells. Most of the restored spread is per-juror hedging. The claim that the panel's within-cell heterogeneity is comparable to Pew's is withdrawn.

**C3. Wasserstein distance: withdrawn from interpretation.** Old: weighted per-cell Wasserstein distance listed as a validation metric. Defect: categories were positioned alphabetically, not in scale order, so the distances are arbitrary. No threshold used it. New: replaced by total variation distance (TVD), which does not depend on category order. The original values remain in `results/validation_results.json` for reproduction only.

**C4. Age cells: relabeled and recomputed.** Old: age cells 30-44 and 45-64. Defect: Pew `F_AGECAT` codes are 30-49 and 50-64; synthetic ages were cut at 44/45, so 68 jurors (7.6% weighted) sat in mismatched cells. New, recut at Pew's boundaries: Q8 "already received" error 30-49 +16.8 -> +18.3 pp, 50-64 +18.5 -> +17.9 pp; Q9 "believe" error 30-49 -14.3 -> -14.6 pp, 50-64 -12.7 -> -13.4 pp. No conclusion reverses.

**C5. Education cells: recomputed, prompt label disclosed.** Old: "HS" cells and the regression's three-level education built from IPUMS EDUC. Defect: EDUC 6 contains "some college, under one year" (6.4% weighted) and "twelfth grade, no diploma" (3.2%), both labeled HS, so synthetic HS-or-less was 43.9% against Pew's 36.5%. New, from detailed EDUCD codes: HS-or-less 37.5%, some college 28.2%, BA+ 34.3%, against Pew `F_EDUCCAT` 36.5 / 29.6 / 33.9. The same mislabel (9.6% weighted) sits in the persona prompts and therefore in the stored responses; it is disclosed, not repaired.

**C6. Regression comparison: numbers updated, conclusion unchanged.** Old: median per-question Pearson r 0.854, sign agreement 80.0%, CI overlap 43.9%, median standardized delta 2.10. Defect: built on the C4 and C5 labels and on a party reference ("independent") that mixed Pew "DK/Refused/No lean" (4.2%) with synthetic pure independents (6.5%). New, with Pew-boundary age, EDUCD education and Republicans as reference: median r 0.897, macro sign agreement 84.6%, CI overlap 43.8%, median standardized delta 2.20. The primary analysis stays in its registered failure band; the secondary (partial) and sensitivity (failure) bands are unchanged. Democrat-minus-Republican contrasts agree in sign on 29 of 31 meaningful coefficients.

**C7. Marginal-error sigma: qualified.** Old: the marginal-error sigma "fails on every question and is the binding constraint" on validation. Defect: the sigma used the raw Pew sample size (Kish design effect 1.82) and ignored the synthetic side's sampling variance, so it overstates failures. New: its pass rates are not calibrated tests. The topline miscalibration itself is real on the expected distributions: TVD 0.018 (Q5) to 0.161 (Q8), macro 0.091.

## What does not change

- Topline directional bias remains the headline failure. Q8 COVID-19 vaccine is still the largest miss (TVD 0.161), followed by Q9 astrology 0.127, Q7 school closures 0.126 and Q11 police 0.109.
- The regression comparison stays in its registered failure band, driven by magnitude (CI overlap, standardized delta), with direction metrics strong.
- The answer-order and cross-model canary findings are untouched.

## Where the corrections apply

Corrected in place: `README.md`, `CITATION.cff`, `.zenodo.json`, `docs/stage-b-w158-results.md`, `docs/literature-bisbee-methods-review.md`, `docs/sanitized-chronology.md` and `docs/w158-marginal-shift-analysis.md`; corrected figures in the docs/ files are marked (c1). Figures 2, 6 and 7 have corrected versions in `figures/` with the suffix `-nov-2026-corrected`; the originals are kept.

Unchanged on purpose: `results/*.json` and `code/` are the original outputs and pipeline, kept so the original calculations replay exactly; they carry the original metric definitions and labels. Pre-registration and planning documents (`docs/corpus-construction-plan.md`, `docs/regression-coefficient-plan.md`) are historical records of what was intended; where their status notes state a result, this file supersedes them.

The corrected essay is at https://corman.io/writing/the-jury/.
