# Animated graph walk

Spec for replacing the two fpp3 graph walks in Part 3 with animation.
Linked from [NARRATIVE.md](NARRATIVE.md) (sec-pruning, slides 5, 9 and 9a).

## Status: implemented

Built with option 1 below, as plain JavaScript rather than OJS:

- `R/graph-walk.R`: `graph_walk()` and `graph_recap()` compute what is shown
  (series, predicate features, keep/prune decisions) and emit it as JSON with
  one `.graph-walk-step` fragment per step. `add_example_series()` adds the
  illustrative smart tv series.
- `resources/graph-walk/graph-walk.{js,css}`: lays out and animates the data,
  stepping with Reveal fragment events. `render(step)` is a pure function of
  the step, so stepping backwards works.
- `index.qmd` only says *what* is walked: the structure, the splits as
  `variable ~ parent` formulas, and the `.predicate`/`.keep` rule.

Ideas used: 1 (frontier strip), 2 (feature badges, threshold line, greyed
series), 3 (group vote outline), 4 (parent leaf ring and "no … split" tag),
5 (device split under two geographies), 6 (running tally). Not used: 7 (rows
of **C**) and 8 (ghost overlay, replaced by the recap slide). Pruned splits
are cut rather than collapsed into the parent.

The rest of this file is the original spec.

## What exists now

There are two sequences of separate slides, each using the `.hierarchy-grid`
layout (formula on top, faceted ggplot on the left, visNetwork graph on the
right):

- **Walk 1 (problem), 5 slides:** `fpp3_plot(k)` + `fpp3_graph(k)` for k = 1..5
  (Total → continent → subContinent [Europe] → country [Western Europe] →
  deviceCategory [France]).
- **Walk 2 (method), 6 slides:** the same steps with hand-picked pass/fail
  `font.background` highlights, plus a final Germany slide.

Slide changes cut between steps: the visNetwork canvas re-lays out from
scratch, so the audience loses track of which nodes are new. The pass/fail
colours (`lightgreen`/`red`) sit outside the depth palette. The jump from
France to Germany isn't explained.

Hand-picked pass/fail is fine. This is an illustration, not a computed result.

## Goal

Each walk becomes **one slide** where every advance (fragment) morphs the
previous state:

- existing nodes keep their positions, and the layout grows smoothly to make room
- new children fade or grow out of their parent
- the time series panel changes in step with the graph

Pruning decisions animate in place, rather than appearing on a new slide.

## Implementation options

Ranked by recommendation.

### 1. Observable JS + d3 transitions, driven by reveal fragments (recommended)

- Export the walk as data from R with `ojs_define()`: nodes (id, label,
  level, parent ids, step introduced, pass/fail, kept), edges, and per-node
  series (date, activeUsers), downsampled to weekly so the payload stays small.
- Draw the graph with `d3.tree` / `d3.stratify`, or with a fixed layered
  layout computed in R. Avoid a force layout, because positions must be
  stable between steps.
- Add hidden step triggers to the slide (`<span class="fragment"
  data-step="3"></span>`). Listen to `Reveal.on("fragmentshown" /
  "fragmenthidden")` and call `render(step)`, which runs d3 enter/update/exit
  transitions. Stepping backwards must work, so `render()` has to be a pure
  function of the step.
- Draw the time-series panel in the same OJS cell, as small multiples (one
  sparkline per visible child). It updates with the same transition, so a
  child node and its series appear together.
- Benefits: true morphing, full control, one dependency already in Quarto.
  Costs: losing visNetwork's click-to-highlight interactivity, unless it is
  reimplemented with a d3 click handler.

### 2. Reveal auto-animate across consecutive slides with stable `data-id`s

- Draw each step as plain HTML/SVG rather than a canvas widget. For example,
  each node is an absolutely positioned `<div data-id="node-Europe">` and
  edges are an SVG overlay. Then reveal's `auto-animate` morphs matching
  `data-id`s between slides.
- The positions come from one final-layout computation in R. Each step shows
  the subset of nodes, so nodes never move unexpectedly. Alternatively,
  recompute per step and let auto-animate tween the positions.
- Edges are the weak point: reveal tweens boxes, not line endpoints. Either
  draw edges as rotated `div`s with `data-id`s, or fade edges in after the
  nodes settle (`data-auto-animate-delay`).
- Benefit: no JavaScript. Cost: more slides in the source, and edges look stiff.

### 3. Keep visNetwork, drive it from fragment events

- One widget per slide, with all nodes present but hidden. On each fragment,
  JavaScript calls `network.body.data.nodes.update({id, hidden: false})`, then
  `network.fit({animation: {duration: 600}})`.
- Fix node positions (`physics: false`, with x/y precomputed in R) so nodes
  don't jump.
- Cost: hacky access to the widget instance (`HTMLWidgets.find()`), and the
  time-series panel still needs separate synced fragments (stacked ggplot
  images with matching `fragment-index`).

## Better ways to explain the algorithm

These are independent of the implementation.

1. **Breadth-first frontier.** Outline the node being expanded. Its children
   grow out of it. A frontier queue drawn as a small strip of chips at the
   bottom shows which nodes are waiting to be expanded. This makes "graph
   search" literal.
2. **Predicate as a feature badge.** As each child appears, a small badge
   shows the feature values against the thresholds of the predicate shown in
   the code, e.g. `mean 3.2 < 10 ✗` and `zeros 61% > 50% ✗`. On the series
   panel, draw the threshold as a dashed line and grey out failing series.
   This connects the predicate on the procedure slide to what the audience
   sees.
3. **All-or-nothing as a group vote.** Draw a rounded hull around the
   siblings of one disaggregation, coloured by the share of children that
   pass. The hull then resolves to kept (solid) or pruned (dashed, collapsing
   back into the parent). This makes the `.keep` rule
   (`mean(x) > 0.5`) visible as a decision about the group, not each child.
4. **Pruned means the parent becomes a leaf.** When a group is pruned, its
   children shrink into the parent and the parent gets a "leaf" outline. The
   audience sees that the parent is still forecast, just not split further.
5. **Crossed dimensions show multiple parents.** The `deviceCategory`
   disaggregation hangs off *every* geography node. Show this by attaching
   device children to two countries at once (France kept, Germany pruned, or
   the reverse) on the same slide, instead of a separate Germany slide. This
   also shows that each node is tested once even with several parents (see
   `prune_walk()` docs in `R/prune.R`).
6. **Running tally.** A corner counter shows series kept / series in the
   complete structure (e.g. `412 / 2,867`), ticking as groups are pruned.
   This sets up the *Pruning pageviews* table that follows.
7. **Constraints follow the graph (optional).** A thin strip showing the
   rows of **C**, one row per kept disaggregation. Rows disappear as
   disaggregations are pruned. This links back to *Reconciliation on graphs*
   in Part 2.
8. **Final ghost overlay.** End the method walk with the complete graph
   ghosted behind the pruned graph. The gap between them is what pruning
   saves.

Colour rules: nodes keep the depth palette (`level_colours`). Pass/fail is an
outline or badge, not a fill, so depth stays readable. Choose one pass/fail
pair that differs from both `level_colours` and `result_colours`, and add it
to the design rules in NARRATIVE.md.

## Walks 1 and 2 as one slide or two

Walk 1 (problem) uses only the graph growing and the series panel, with no
badges, hulls or votes. Walk 2 (method) replays the same build with ideas 1–6
layered on. Both can share one OJS component with a `mode` flag
(`"explore"` / `"prune"`), so the replay looks identical up to the pruning
annotations.
