# Favorita case study

Plan for reworking the *Results (Favorita)* block of Part 3 (`sec-pruning`,
slides 11–14 in [NARRATIVE.md](NARRATIVE.md)). This file sets the order and
gathers every number the slides need, with where each one comes from. The
slides haven't been changed yet.

Source repo: `~/github/paper-graph-pruning` (call it *paper* below). Most
numbers come from `_dev/prune-rules.md` (the 2026-09-12 and 2026-09-14
dimsub entries), `_dev/prune-results.md` (batch 4) and
`_dev/RECONCILE-KRON-PLAN.md`. Talk data lives in `data/favorita-*.csv`.

## Status (2026-10-23): built in index.qmd, fewer dimensions vs cv-040

The slides are built in `index.qmd` (Part 3, *Results*, 13 slides). There
is no open-question slide, and the *Pruning the supply chain* slide is
removed. **Where this section disagrees with the rest of the file, this
section wins**: the sections below were written for `class-state` /
`cut-100`, distinct-series counts and Gaussian scores.

**The pair is `(perishable/family) * state * type * cluster` (rule
`family-state-type-cluster`) vs `cv-040`.** Both are counted as every
series in every node, the F1–F4 count: 5,764 vs 6,176 at the first origin.

- **Why this subset:** it overlaps pruning about 7.6× more than
  `class-state` at the same size (844 vs 111 shared series), because
  `cv-040` mostly keeps family-level series crossed with locations.
- **Why pruning has no product-only path:** perishable's CV is 0.42, just
  over 0.4. With a 1-of-2 vote the perishable split fails, which cuts off
  the family, class and item_nbr nodes (all nested under perishable).
- **How it was run:** the paper's own dimsub functions under R 4.5.2
  (`/opt/R/4.5.2`), without editing `_targets.R`. The outputs are in
  `data/favorita-ets/{dimsub,reconcile-dimsub,reconcile-dimsub-paths}/rule=family-state-type-cluster/`.
  To make it part of the pipeline, add the rule to `dimsub_rules`.

Accuracy (sample-path sCRPS, MinT(WLS); `data/favorita-accuracy.csv`):

| | Fewer dimensions | Pruning |
|---|---|---|
| Own series, 3 origins: base → MinT | 0.504 → 0.489 | 0.484 → 0.477 |
| Shared (920 over 3 origins): MinT sCRPS / RMSSE | **0.392 / 0.597** | 0.408 / 0.621 (base 0.428 / 0.635) |
| Skill vs base, first origin | 4.0% | 2.2% |
| Skill vs complete-graph reconciliation, first origin | 6.8% | 7.3% |

Pruning is slightly better on each method's own series (4.0% lower sCRPS
before reconciling, 2.4% after). Fewer dimensions reconciles the shared
aggregates better. Both beat reconciling everything by about 7%.

**Costs** are at the first origin (`data/favorita-cost.csv`). Every series
in every node is charged its own representative's measured fit and
simulate time, duplicates included:

| | Fewer dimensions | Pruning | Complete |
|---|---|---|---|
| Total | ~46 min | ~1.0 h | ~220 h ≈ 9 days |

Reconcile times come from the timing files, with path times × 15 (measured
for 200 of 3,000 draws). Memory is computed from the counts: 2.2 GB vs
2.4 GB, against 26.5 TB for the complete set.

The pruning example is deli item 732007, split into Babahoyo and Quevedo
in Los Rios, against item 732006, which isn't split.

## The argument in one line

Forecasting and reconciling every Favorita series costs too much time and
memory. The usual fix is to drop dimensions. Pruning with a similar budget
keeps every dimension and its forecasts are at least as accurate. Where the
two share series they are equally accurate, so pruning's advantage is
*which* series it keeps.

## Slide order

| # | Slide | Layout | Status |
|---|---|---|---|
| F1 | Grocery sales at scale | photo + text | keep (fix count, see open items) |
| F2 | The dimension graph | figure panel | keep |
| F3 | Forecasting everything: time | full-width table | **new** |
| F4 | Forecasting everything: memory | full-width table | **new** |
| F5 | The usual approach: fewer dimensions | figure panel | **new** |
| F6 | Pruning on a similar budget | figure panel | **new** (replaces *Pruned dimension graph*) |
| F7 | Two ways to spend ~5,500 series | two graphs side by side | **new** |
| C1 | Cost of each strategy: time | full-width table | **new** |
| C2 | Cost of each strategy: memory | full-width table | **new** |
| F8 | Which forecasts are more accurate? | full-width chart | **new** (replaces *Pruned reconciliation* ×2) |
| F9 | Not a fair comparison | text + figure panel | **new** |
| F10 | Like for like: shared series | full-width chart | **new** |
| F11 | A fairer comparison: skill | chart + callouts | **new**, last Favorita evaluation slide |

About 13 slides, roughly 11 minutes. (The canvas numbers them F1–F13 in
order; this file keeps the original IDs.)

Mockups of every slide: the *Favorita slide mockups* design canvas
(<https://claude.ai/artifact/5biWwFudD7QgtmVeSYM7DB>), sources in
`_dev/favorita-mockup/project/` (scratch, not for the repo).

**Counting series.** F1–F4 count every series in every node (1,277,667,
`sum(favorita_nodes$complete)`), not the 361,311 distinct ones, and scale
costs to that count (no sharing of models between duplicated series). The current *Accuracy at depth* slide
doesn't fit this argument. Cut it, or move it to after F4 as an aside ("and
the deep series don't even forecast well").

After F10 the talk goes on to *Opportunity* (supply chain, more dimensions)
as before. F5–F7 already make the "grouped constraints drop dimensions,
graph constraints drop series" point, so the GA *More dimensions* slide
can be shorter or cut (see the open item in NARRATIVE.md).

---

## F1. Grocery sales at scale (keep)

Corporación Favorita: monthly product sales across stores in Ecuador.

- Product: `perishable / family / class / item_nbr`, 4,000 items
- Location: `((state / city) * type * cluster) / store_nbr`, 54 stores
- Crossed: **65 dimension-graph nodes**, 157 edges, up to 9 levels deep
- **1,277,667 series** (every series in every node). Only 361,311 are
  distinct, since an item sold in one store is the same series in every
  node above it, but the slides don't make that distinction.
- ETS base forecasts, 12 months ahead, 3 forecast origins (12/18/24 months
  of training data).

## F2. The dimension graph (keep)

The current slide as it is: node fill = series per node on a log scale. The
deepest node (`item_nbr × type × cluster × store_nbr`) alone holds 174,162
positions.

## F3. Forecasting everything: time

Point: before any accuracy question, the complete set costs a lot just to
produce. Figures are **per forecast origin**, in compute hours, scaled from
the measured run (`data/favorita-compute.csv`) to all 1,277,667 series.
Give no multi-origin total: "47 h" next to "6 days" raised questions.

| Stage | Work | Time |
|---|---|---|
| Base forecasts (ETS) | 1,277,667 models | 76 h (measured 21.4 h × 3.54) |
| Sample paths | 3,000 paths × 12 months | 61 h (17.2 h × 3.54) |
| Reconcile means | 1.73M constraints | 3 h (measured, already over every node) |
| Reconcile sample paths | 3,000 draws | ~90 h (measured ~6 h for 200 draws × 15) |
| **Total** | per forecast origin | **~230 h ≈ 10 days** |

Reveal the rows one at a time (`fragment_table()`), with a bar column for
each stage's share.

Callout (caution): *This is monthly data and one model. Daily data, or
model selection across several models, multiplies it.*

Notes for the speaker:

- 1.73M constraint rows = for each of the 157 edges, one row per series in
  the parent node (computed from `favorita-nodes.csv` / `favorita-edges.csv`).
- The 3 h for reconciling means was measured with the custom sparse solver.
  An off-the-shelf reconciliation hits F4's memory limits first; consider
  showing that row as "infeasible" instead.

## F4. Forecasting everything: memory

Point: getting probabilistic forecasts is a memory problem, not just a time
problem. Mean forecasts fit in memory. The distributions and the
covariance don't.

All $n$ = 1,277,667 series, 8 bytes per number. One memory figure per row
with a log-scale bar beside it; no RAM comparison, and none of the custom
solver tricks.

| Needed for | Matrix size | Memory |
|---|---|---|
| Point forecasts | $n$ × 12 months | 123 MB |
| Probabilistic forecasts (sample paths) | $n$ × 12 × 3,000 draws | **368 GB** |
| Reconciling, diagonal weights | $n \times n$ projection | **13 TB** |
| Reconciling, full weights (shrinkage) | $n \times n$ weights + projection | **26 TB** |

The diagonal weights themselves are only 10 MB, but the projection
$\mathbf{I} - \mathbf{W}\mathbf{C}'(\mathbf{C}\mathbf{W}\mathbf{C}')^{-1}\mathbf{C}$
is a dense $n \times n$ matrix whatever $\mathbf{W}$ is.

Q&A only: off-the-shelf reconciliation (`FoReco::csrec()`) ran out of
memory, the complete graph was reconciled with a custom Kronecker /
conjugate-gradient solver, and its Hutchinson variance estimates were
miscalibrated (paper `prune-results.md`, batch 4).

Hand-off line: *So in practice, nobody forecasts all of it.*

## F5. The usual approach: fewer dimensions

Choose the dimensions before forecasting and keep **every** series in them.
Our example is the paper's `class-state` dimension subset:

`(perishable / family / class) * state`

- Drops `item_nbr`, `city`, `type`, `cluster` and `store_nbr` entirely
- 8 of the 65 nodes, **5,643 series** (5,762 positions)
- A complete grouped structure with a common bottom (`class × state`, 4,831
  series), so $\mathbf{S}$ exists and bottom-up works

Figure: that subset's own dimension graph, a 4-chain crossed with a 2-chain
drawn as a Hasse diagram, the same style as the tourism *A graph of
dimensions* slide (`visnetwork_dims()`).

Coherency constraints, a few examples (`.figure-band` or a note callout):

$$
\begin{aligned}
y_{\text{Total}} &= \textstyle\sum_{s \in \text{states}} y_{s} \\
y_{\text{Pichincha}} &= y_{\text{perishable, Pichincha}} + y_{\text{non-perishable, Pichincha}} \\
y_{\text{GROCERY I, Pichincha}} &= \textstyle\sum_{c \in \text{GROCERY I}} y_{c,\ \text{Pichincha}}
\end{aligned}
$$

10 edges, 967 constraint rows (vs 157 edges, 1.73M rows).

Callout (caution): *No forecasts for any item or any store.* These are
exactly the forecasts stock decisions need.

## F6. Pruning on a similar budget

Same graph, all 65 nodes, pruned by graph search with the **cut-100** rule:

- predicate: at least 100 sales every month
- pruning rule: keep a split if > 75% of its disaggregates pass
- **5,315 / 5,412 / 5,529 series** (origins 12/18/24), about the same as
  `class-state`'s 5,643

Constraints have the same form, but only for splits that are kept, so the
structure is an unbalanced graph (Part 2):

$$
\begin{aligned}
y_{\text{Total}} &= \textstyle\sum_{s \in \text{states}} y_{s} && \text{kept} \\
y_{\text{item } i} &= \textstyle\sum_{k \in \text{stores}} y_{i,\ k} && \text{kept for high-volume items} \\
y_{\text{item } j} &\ \ \ \text{(no split)} && \text{pruned: low-volume item, item-level forecast only}
\end{aligned}
$$

Callout (tip): *Every dimension kept: some item × store forecasts, where the
volume supports them.*

Item numbers for the example are still needed: pick one kept and one
pruned item × store split from the cut-100 selection at origin 12.

## F7. Two ways to spend ~5,500 series (side by side)

Two copies of the complete 65-node dimension graph next to each other, with
the existing layout from `favorita-nodes.csv` and **one shared log colour
scale** (the existing `favorita_fill`). Fill = series kept in that node; a
node with nothing kept is white with a grey dashed outline (the deck's
"fails" style).

| | Fewer dimensions (`class-state`) | Pruning (`cut-100`) |
|---|---|---|
| Nodes with any series | **8 of 65** | **65 of 65** |
| Series | 5,643 | 5,315 |
| Deepest node kept | `class × state` (4,831) | every node, thinned (e.g. 444 of 174,162 in the deepest) |

Data: `favorita-nodes.csv` already has `complete` and `pruned` (cut-100,
origin 12). Add a `dimsub` column: equal to `complete` for nodes 1, 2, 3, 6,
11, 14, 22, 34 (`Total`, `perishable`, `state`, `family`,
`perishable × state`, `class`, `family × state`, `class × state`) and 0
elsewhere. Check: those nodes sum to 5,762 positions.

Layout: the current panel is 744 × 560. Two side by side need roughly
560 × 430 each, full width, with one shared legend underneath and a
one-line title above each graph. The band formula can go; F5/F6 already
show it.

Takeaway (fragment): *Grouped constraints drop dimensions; graph constraints
drop series.*

## C1. Cost of each strategy: time

Same table style as F3, one column per strategy, and a final row with the
complete total from F3 for comparison. Per forecast origin (origin 12),
every series in every node counted, as in F1–F4.

| Stage | Fewer dimensions (5,762) | Pruning (14,432) |
|---|---|---|
| Choose series and constraints | 1 s | 45 s |
| Base forecasts (ETS) | 26 min | 1.6 h |
| Sample paths | 17 min | 44 min |
| Reconcile means | 31 s | 3 s |
| Reconcile sample paths (3,000 draws) | 35 s | 2.8 h |
| **Total** | **~45 min** | **~5.2 h** |
| Complete (1,277,667), for comparison | ~230 h ≈ 10 days | |

Callout (tip): *Both are feasible: about 45× (pruning) and 300× (fewer
dimensions) cheaper than forecasting everything.*

Sources, all in the paper store `data/favorita-ets/`:

- Base forecasts and sample paths: the measured per-series `fit` times of
  each strategy's retained series (the `fit_cost_pruned()` counterfactual
  in `application/R/review.R`), scaled from distinct series to every
  series in every node. cut-100: 2,179 + 978 s over 5,315 distinct, × 2.715.
  class-state: 1,548 + 1,012 s over 5,643 distinct, × 1.021.
- Choosing: `prune/rule=cut-100/origin=12/timing*.parquet` (3 s select +
  42 s structure); `dimsub/rule=class-state/...` (under 1 s).
- Reconciling: `reconcile-pruned[-paths]/` and `reconcile-dimsub[-paths]/`
  timing sidecars, `method=wls`, origin 12; path times measured for 200
  draws, × 15. These are not scaled to every series in every node.

## C2. Cost of each strategy: memory

Same rows as F4, plus a total and the complete total for comparison.

| Needed for | Fewer dimensions (5,762) | Pruning (14,432) |
|---|---|---|
| Point forecasts | 0.6 MB | 1.4 MB |
| Probabilistic forecasts (sample paths) | 1.7 GB | 4.2 GB |
| Reconciling, diagonal weights | 0.3 GB | 1.7 GB |
| Reconciling, full weights (shrinkage) | 0.5 GB | 3.3 GB |
| **Total** (points + paths + full weights) | **2.2 GB** | **7.5 GB** |
| Complete (1,277,667), for comparison | 26.5 TB | |

Callout (tip): *Gigabytes, not terabytes: full shrinkage weights become
feasible again.*

## F8. Which forecasts are more accurate?

Each strategy scored on **its own** series, MinT(WLS), sample-path scaled
CRPS (scaled by the in-sample seasonal-naive error, so values are
comparable across series; lower is better).

Chart: only the two sets from F5–F7. A grouped column chart from zero,
one group per strategy, a base bar and a MinT(WLS) bar in each
(`result_colours`):

| | base sCRPS | MinT(WLS) sCRPS |
|---|---|---|
| Fewer dimensions (`class-state`, 5,643) | 0.557 | 0.554 |
| Pruning (`cut-100`, 5,315) | 0.489 | 0.481 |

The zero baseline shows reconciliation's effect as small and the
strategy gap as large. Callout (fragment): *Pruned forecasts score 12%
lower before reconciling, 13% after.*

The other size points, for reference and Q&A (at every size, pruning is
below the dimension subset closest in size):

| strategy | rule | eval n (3 origins) | base sCRPS | MinT sCRPS | base RMSSE | MinT RMSSE |
|---|---|---|---|---|---|---|
| pruned | `cv-035` | 901 | 0.480 | **0.473** | 0.724 | 0.719 |
| dimsub | `family-state` | 1,803 | 0.519 | 0.511 | 0.801 | 0.793 |
| pruned | `zero-010-all` | 2,232 | 0.440 | **0.417** | 0.659 | 0.646 |
| pruned | `cut-100` | 16,256 | 0.489 | **0.481** | 0.760 | 0.750 |
| dimsub | `class-state` | 16,929 | 0.557 | 0.554 | 0.870 | 0.866 |
| dimsub | `class-state-city` | 26,244 | 0.548 | 0.545 | 0.861 | 0.856 |
| pruned | `zero-002` | 35,295 | 0.494 | **0.489** | 0.773 | 0.765 |

Source: paper `_dev/prune-rules.md`, 2026-09-14 table (from a clean
`tar_make()`; targets `accuracy_summary_tbl` and
`dimsub_accuracy_summary_tbl`).

**On the CRPS skill score.** Per-series skill (`1 − arm/reference`) is unsafe
here. The paper dropped it because a few intermittent series have a
near-zero reference, which sends the ratio to ±∞
(`accuracy_summary()` docstring). Use one of these instead:

- Plot sCRPS directly; it is already scaled. (Recommended for the chart.)
- Pooled skill over base forecasts, as a ratio of means:
  `1 − mean(MinT sCRPS) / mean(base sCRPS)`. For the matched pair:
  cut-100 **1.6%**, class-state **0.5%** (RMSSE: 1.3% vs 0.5%). This is
  reconciliation's own gain within each set. Good for one line in a callout.

## F9. Not a fair comparison

The obvious objection: F8 scores **different series**.

- The gap is there before reconciliation: base sCRPS is already 0.489 vs
  0.557. Most of the difference is *which* series, not *how* they're
  reconciled.
- Pruning tests forecastability, so it keeps the easier series by
  design. `cut-100` is a volume filter, the most biased rule in the set.
- The two sets share only **~540 series per origin**, about 10% of each.

Counterpoint, callout (tip): *But the pruned set is the more useful one.*
It has item × store forecasts for the products that sell, which is where
ordering decisions happen. The dimension subset never forecasts an item or
a store, however much it sells.

Can be one photo + text slide, or the F8 chart greyed out with the
callouts below it.

## F10. Like for like: shared series

Score both strategies' MinT(WLS) forecasts on the **intersection** of their
series (matched by the store-wide `rep_id`, so it's literally the same
series in both), with base forecasts as the reference.

`class-state` ∩ `cut-100`: **538 / 541 / 548 series** (origins 12/18/24),
1,627 in total.

| | RMSSE | sCRPS |
|---|---|---|
| Base forecasts | 0.750 | 0.510 |
| Fewer dimensions, MinT(WLS) | **0.741** | **0.493** |
| Pruned, MinT(WLS) | 0.742 | 0.498 |

Chart: a dot plot, one row per forecast set, two facets (RMSSE, sCRPS), in
`result_colours` (base stays orange).

Takeaway (tip): *Even where fewer dimensions is strongest, pruning ties.*

**This test favours fewer dimensions by construction.** The intersection
can only contain series in `class-state`'s 8 nodes, where fewer
dimensions keeps all 5,643 series and pruning keeps 516 (283 of 4,831
class × state cells). Each shared series is reconciled against complete,
high-volume aggregate siblings under fewer dimensions, but against sparse
siblings and deeper, noisier children under pruning. The mirror test (item
× store series) is impossible, since fewer dimensions has no forecasts
there. So F10 is a fair test of one claim only: reconciling through the
uneven pruned graph doesn't damage the aggregates. Frame it as fewer
dimensions' home ground.

Paper intersections (2026-09-12, RMSSE / sCRPS): tied on `cut-100` and
`zero-002` (the large overlaps); fewer dimensions ahead on `cv-040` (77–176
series per origin) and `cut-100-all` (21), which are small enough to be
noise. Likely mechanisms, untested: correlated errors across items in a
store (diagonal weights assume independence), biased ETS means on short,
intermittent series adding up through the sums, and noisy in-sample
variances giving deep series too much weight.

## F11. A fairer comparison: skill

The last Favorita evaluation slide. Each strategy on its own series,
scored against a reference forecast that every series has, as pooled skill
(`1 − mean(strategy sCRPS) / mean(reference sCRPS)`, a ratio of means, so
no per-series blow-ups). Comparing each strategy with a reference on its
own series cancels much of the "pruning kept easier series" effect.

| reference | fewer dimensions (`class-state`) | pruning (`cut-100`) |
|---|---|---|
| base forecasts | 0.557 → 0.554: **0.5%** | 0.489 → 0.481: **1.6%** |
| reconciling the complete graph | 0.584 → 0.554: **5.1%** | 0.513 → 0.481: **6.2%** |

Source: paper `prune-rules.md`, 2026-09-14 table (`complete wls` column,
sample-path sCRPS). Chart: grouped columns, one group per reference, bars
in strategy colours (pruning navy, fewer dimensions grey).

Side note on the slide: reconciling the complete graph is worse than not
reconciling at all (0.513 vs 0.489 on the pruned series).

Callout (tip, fragment): *Comparable gains, slightly favouring pruning,
with every dimension kept.* Plus: one run per strategy, no uncertainty
yet. Don't call it a win.

## Q&A notes: other fair evaluations (no slide)

*How do we fairly compare forecasts of different sets of series?* Four
candidates:

1. **Skill against a shared reference** (used in F11). Base or
   complete-graph forecasts exist for every series; the result depends on
   which reference is chosen.
2. **A target set fixed by the decision.** Score the series a planner
   needs (e.g. item × store for the top items). Each method must supply
   them: fewer dimensions by disaggregating its class × state forecasts,
   pruning by disaggregating from the nearest kept ancestor.
3. **Cost of the decisions.** Inventory or newsvendor cost from ordering on
   each method's forecasts, not forecast error.
4. **Accuracy for equal cost.** Accuracy against compute or memory for many
   rules of each kind; compare the frontiers rather than single matched
   pairs.

5. A random-subset baseline of the same size and nodes as a pruned set,
   to separate selection from structure.

---

## Data needed

| File | Contents | Source | Status |
|---|---|---|---|
| `data/favorita-nodes.csv` | add `dimsub` column | derive from `complete` (F7) | todo |
| `data/favorita-cost.csv` | F3/F4 tables | numbers above | todo (or write inline with `tribble()`) |
| `data/favorita-strategies.csv` | F8 table | paper `accuracy_summary_tbl`, `dimsub_accuracy_summary_tbl` | todo |
| `data/favorita-intersection.csv` | F10 table | paper, intersection of `dimsub_eval_sets` × `eval_sets` | **needs re-scoring** |
| `data/favorita-compute.csv` | already there | | used by F3 |
| `data/favorita-prune.csv`, `favorita-depth.csv` | no longer used if *Pruned reconciliation* / *Accuracy at depth* are cut | | |

## Open items

1. **F10 uses Gaussian sCRPS.** The intersection numbers come from the
   2026-09-12 run, before the dimsub arm had sample-path CRPS. Everything
   else uses sample-path sCRPS, and batch 4 showed Gaussian sCRPS was
   miscalibrated for the *complete* graph. Both arms in F10 are small
   selections, where Gaussian and sample-path sCRPS agreed within 0.6%, so
   the result probably holds. Still, re-score the intersection from
   `reconcile-dimsub-paths/` and `reconcile-pruned-paths/` (no new
   reconciliation needed) so every slide uses one measure. Add a
   complete-graph MinT row while at it.
2. **Series counts in F5–F7.** F1–F4 now count every series in every
   node (1,277,667). F5–F7's budgets are still distinct series (5,643 vs
   5,315). Counted the F1–F4 way, as C1–C2 do, they are 5,762 vs
   14,432, no longer the same size. Either keep distinct counts there and
   say so, or re-match the sizes on the new count.
7. **Complete reconciliation time in F3.** The talk's
   `favorita-compute.csv` has 10,381 s (2.9 h), but the paper's
   `reconcile/method=wls/origin=*/timing.parquet` sidecars say 67,255 /
   13,130 / 11,041 s (18.7 / 3.6 / 3.1 h) at origins 12 / 18 / 24. Find out
   which run the CSV came from before quoting a number.
3. **No compute timing for the dimsub arm.** `compute_timing_tbl` doesn't
   cover `dimsub_*`. A rough estimate is ~20 core-min of base forecasts
   (5,643 × 0.21 s) and seconds to reconcile. If F3/F4 are to be followed by
   a cost comparison ("both fit on a laptop: ~1.6 GB of paths, a 250 MB
   covariance, so full MinT(shrink) is possible again"), add dimsub to
   `summarise_compute_timing()`. Pruned cut-100 is already known: about 54
   min per origin in total (2,200 s base, 988 s paths, 64 s structure, 5 s
   reconcile).
4. **Size match is approximate and favours pruning's volume filter.**
   `cut-100` is the closest pruned rule to `class-state` but also the most
   volume-biased. Mention it in F9 (it's part of "not fair"). The paper
   wants a less volume-biased rule (CV / zero-proportion) at ~16–27k series,
   and that hasn't been run yet.
5. **Example names in F5/F6.** `GROCERY I` and `Pichincha` are real
   Favorita family/state values. The F6 kept and pruned item × store splits
   still need to be picked from the cut-100 selection.
6. **NARRATIVE.md** needs its *Results (Favorita)* list (11–14) replaced with
   F1–F10 once the slides are built.
