# Narrative

Slide-by-slide map of the talk's argument in `index.qmd`. 60 minute seminar
at the University of Auckland (18th November 2026): ~50 min talk, ~10 min questions. The audience
is students and staff. Examples carry over from the Melbourne version (Melbourne visitors, Melbourne
pedestrians).

The talk has three phases, each with **one running example**, and each phase
hands off to the next:

| Phase | Running example | Hands off with |
|---|---|---|
| 1. Software for forecasting at scale | the fable data model | "How are the series related?" |
| 2. Forecast reconciliation with graphs | Melbourne visitors (origin × purpose), plus purpose-built examples for structures it can't show; tourism (`Purpose * State`) and pedestrians show each structure in software | Exploring a graph by clicking through it, which leads into walking a much bigger graph |
| 3. Pruning graphs | illustrated with the supply chain tables, **explained with fpp3 pageviews**, **results on Favorita** | Graph constraints drop useless series rather than useful dimensions |

Design rules:

- Graph nodes are coloured by depth (`level_colours`: #8E8E8E, #084887,
  #8093F1, #FBB13C, #B388EB) on every graph, through `colour_by_level()` in
  `visnetwork_hierarchy()` / `visnetwork_graph()`, and every graph (DAGs
  included) is drawn top-down by depth. Edge colours (`constraint_colours`:
  teal #1B998B, magenta #C33C8A, grey) mean "which constraint /
  disaggregation path".
- One palette across CSS and R: `custom.scss` `$deck-*` variables mirror
  `deck_colours` / `level_colours`. Navy #084887 is the accent for terms,
  links and note/paper/link callouts; green #2E7D32 for tip and question
  callouts; amber for caution; red only for incoherent/important.
- Callout meanings: note = definition or example, tip = takeaway, question =
  bridge, caution/important = problem, paper = citation.
- Four slide layouts: photo + text (words only); figure panel
  (`.figure-left` / `.figure-right`, the graph walk's grey panel with an
  optional monospace `.figure-band` formula) in place of the photo for any
  graph; full-width chart with callouts below for results and tables; and
  full-width code + output, no photo. Plots use `theme_deck()` (set as the
  default theme) and render as SVG.
- Favorita result plots use `result_colours`, so they never reuse a graph
  level colour. A forecasting stage keeps its colour across plots (base
  forecasts are always orange, MinT always green).
- fpp3 is only used to explain the problem and method. Every result comes
  from Favorita, and Favorita appears only after the method is explained.
- The fpp3 walks compute every pass/fail from the real predicate and `.keep`
  rule (`graph_walk()` / `graph_recap()` in `R/graph-walk.R`). The one
  illustration is a fake *smart tv* series under Western Europe (a single
  page view), which isn't in this extract of the data.
- Pass/fail is an outline, never a fill, so depth stays readable: ink solid
  (#1A1A1A) with a tick passes, grey dashed (#5E5E5E) with a cross fails.
  `result_colours` and Dark2 already use every hue family, so pass/fail is
  monochrome. A pruned split is *cut*: a snip across its edges, the edges
  retract, then its series drop away.

## sec-title

- Title, links.

## sec-software — Part 1 (<10 min)

**Intent:** Forecasting means many related series. fable turns many series ×
many models into one consistent, probabilistic workflow. The code comes later,
after each coherence structure is explained as a graph.

1. *Forecasting in practice*: rarely one series; examples; M5. The examples
   are listed in talk order: visitors (Part 2), page views and product sales
   (Part 3).
2. *Forecasting is more than fitting a model*: `workflow.svg`; consistent,
   extensible, probabilistic.
3. *A tidy data model*: one slide covering overview → tsibble → mable →
   fable. Bridge: how are the series related?

## sec-reconciliation — Part 2 (~20 min)

**Intent:** Reconciliation makes forecasts coherent and more accurate.
Hierarchical ⊂ grouped ⊂ graph coherence. Graphs describe structures the
classical framings can't (unbalanced, disjoint), are reconciled by projection
onto C, and give a vocabulary for exploring structured series.

1. *Basics* ×3: Melbourne visitors = Interstate + International;
   incoherence; S; MinT; "matrices get unreadable, consider graphs".
2. *Hierarchical* ×2: Visitors → Interstate / International; Interstate →
   NSW / QLD / Other states; polytree.
3. *Grouped* ×3: Visitors by purpose (Holiday / Business); origin × purpose
   as two trees, then as one DAG.
3a. *Grouped coherence in software* ×3: `tourism |> aggregate_key(Purpose *
   State)`; fit ETS + `reconcile_mint()`; forecast plot + accuracy (mint
   beats ets, the payoff of the MinT slide).
3b. *The structure lives in the key*: keys are graph nodes. Bridge: what
   about time?
4. *Temporal* ×3: Year/Quarter/Month looks like a polytree, but adding the
   4-month periods makes it grouped, so it's a DAG; cross-temporal.
5. *Temporal coherence in software*: Melbourne pedestrians, `aggregate_index()`,
   presented as the time counterpart of `aggregate_key()`.
   *Cross-temporal* ×2: Origin × Year/H1/H2 graph (grouped), then size:
   45 tourism series × 7 temporal aggregates = 315 per year.
   *Three kinds of coherence*: hierarchical / grouped / graph overview
   (from talk-pruning-graphs' "Reconciliation recap").
6. *Graph coherence*: no common top or bottom needed.
7. *Unbalanced graphs* ×5: mixed-frequency Profit / Sales / Costs; GDP I and E,
   ending on "no common bottom series means no S".
8. *Disjoint graphs*: cross-validation folds of Melbourne visitors.
9. *Reconciliation on graphs*: "without S, describe the constraints
   directly"; C matrix, projection, equals MinT for hierarchical/grouped.
10. *Exploring data with graphs*: the tourism data by state and
    region; graph vocabulary.
10a. *The dimension graph* ×2: tourism `Purpose * (State / Region)` with one
   node per combination of keys, drawn as a Hasse diagram (Purpose steps
   down-left, State / Region down-right). First slide: structure only,
   neutral labelled boxes, no colour. Second: the same layout with node area
   showing the number of series (6 nodes, 425 series, 304 in the deepest
   node); any per-node feature could be shown this way. From the "Dimension
   graph" nugget in paper-graph-coherency's `_dev/NUGGETS.md`.
10b. *Graph explorer*: drill down through the 425 tourism series by clicking,
   with the dimension graph inset as the menu (see
   [GRAPH-EXPLORE.md](GRAPH-EXPLORE.md)). Five scripted clicks as fragments,
   ending on Holiday · VIC gaining a second parent (the series graph is a DAG).
11. *Recap*: set diagram; what graphs bring. Bridge: clicking through 425
    tourism series is easy, so what about much bigger graphs?

## sec-pruning — Part 3 (~20 min)

**Intent:** Many dimensions mean exponentially many series, mostly deep,
noisy and misspecified. Graph coherence lets us prune uninformative subgraphs
with a feature-based graph search. At scale this improves accuracy, cuts
compute, and lets us keep more dimensions.

*Problem*

1. *Breadth vs depth*: dimensions add information; tourism `Purpose * State`
   (45 series) grows to 425 with `Region`; the curse of dimensionality.
2. *Breadth vs depth*: hierarchical supply chain table, revealed row by row.
3. *Breadth vs depth*: grouped supply chain table, revealed row by row.
4. *Forecasting textbook pageviews*: fpp3 data,
   `deviceCategory*(continent/subContinent/country)`. Too many to click
   through, so walk the graph one split at a time.
5. Graph walk (fpp3), one animated slide: Total → continent →
   subContinent → Western Europe by country → France by device.
6. *Quality vs quantity*: deep series are intermittent and noisy, which leads
   to misspecification at scale (MinT's W_h is estimated from every series).
   This now follows the walk, so the claim comes after the evidence.

*Method (fpp3)*

7. *Idea: graph pruning* ×2: don't forecast them; the pruned structure is an
   unbalanced graph (Part 2); all-or-nothing; predicate and pruning rule.
8. *The graph pruning procedure*: graph search; forecastability features.
9. Graph walk with pruning (fpp3), one animated slide: continent kept (5/6),
   subContinent kept (4/4), Western Europe by country pruned (3/9), by
   device pruned (2/4, a tie), Northern Europe by device pruned (1/3).
   Walk 1 reaches France; walk 2 can't, because the country split is pruned.
9a. *Recap*, plays itself: depth-first over every geography (continent
   first, 4 of 17 splits kept), shrinks aside, then deviceCategory first
   (5 of 20 kept). The variable being split is underlined.
10. *Pruning pageviews*: `prune_aggregates()` code; series by depth, complete
    vs pruned.

*Results (Favorita)*

11. *Grocery sales at scale*: Favorita structure, 361,311 series.
12. *Accuracy at depth*: deep series fit better but forecast worse; OLS
    blow-up (off the chart).
13. *Pruned reconciliation*: relative RMSSE/sCRPS vs series retained.
14. *Pruned reconciliation*: compute time.

*Opportunity*

15. *Pruning the supply chain*: complete vs depth ≤ 3, row by row.
16. *More dimensions* ×2: the raw GA dimensions (171 trillion → 208,984);
    grouped constraints drop dimensions, graph constraints drop series.

## sec-close — Future work (~10 min with questions)

- *Final comments*: three key ideas, one per phase; future work.
- Thanks, references.

## Overall arc

fable forecasts collections of related series. Reconciliation needs a
structure, and graphs describe any coherent structure (shown on Melbourne
visitors, time, GDP, CV folds), each followed by its software (tourism with
`aggregate_key()`, pedestrians with `aggregate_index()`). Big graphs are mostly noise (supply chain
tables, then the fpp3 walk), so prune them with a feature-based graph search
(explained on fpp3). On Favorita, pruning is more accurate and far cheaper,
and it lets us keep every dimension.

## Open items

- The dimension graph slides now sit in Part 2, so Part 3's *Breadth vs
  depth* repeats the 425-series figure the explorer has already shown.
  Consider pointing back to it there.

- *Pruning the supply chain* and the GA *More dimensions* slide make the same
  point twice; consider cutting one if Part 3 runs long.
- Hierarchical coherence uses `PXL_20230626_200731948.jpg`, a personal photo
  that may come from the earlier conference version; check it still fits.
- GDP spans 3 slides; it could be built as fragments on 2 (I, then I + E).

---

# Change log: cross-part links (2026-10-22)

The slide order already matched this map, so this pass added links so each
part answers or sets up the next:

- Part 1's question (why did reconciliation help?) is answered on the MinT
  slide, and Part 1's examples list the talk's datasets in order.
- GDP ends on "no S", which *Reconciliation on graphs* answers.
- The exploring slide reuses the tourism data. The recap ends on "what about
  much bigger graphs?", which Part 3 opens with by growing tourism, then the
  fpp3 walk.
- Pruning is tied back to unbalanced graphs and to MinT's W_h.
- Favorita is introduced in the words of Part 1's example.
- Final comments has three key ideas, one per part (it had four).

# Change log: restructure from the conference version (2026-10-22)

What was changed, and why:

- **Part 1:** added the workflow slide, which the README planned and
  `workflow.svg` already covered. Merged the two duplicate data-model slides.
  Moved the `pedestrian` / `aggregate_index()` detour into Part 2's temporal
  section. Added a forward reference for `reconcile_mint()`.
- **Part 2:** replaced the conference-attendee examples (Academic/Industry,
  Domestic/International, CV folds) with Melbourne visitors, so the basics,
  hierarchy, grouped and disjoint slides share one example. Moved
  *Reconciliation on graphs* up to directly after disjoint (it had sat 16
  slides after MinT). Moved *Exploring data with graphs* to just before the
  recap. Gave the unbalanced sub-slides proper `###` titles.
- **Part 3:** the dataset order was fpp3 → Favorita → fpp3 → Favorita → fpp3.
  It is now supply chain tables (illustration) → fpp3 (problem, method) →
  Favorita (all results) → supply chain / GA (opportunity). Replaced the
  single supply chain gt table with the paper's hierarchical, grouped and
  pruned tables, revealed row by row with `fragment_table()`. Moved *Quality
  vs quantity* after the first walk.
- **Design:** depth palette applied to all graph nodes; separate result
  palette for the Favorita plots.
