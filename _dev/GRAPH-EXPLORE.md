# Interactive graph explorer

Spec for an interactive tool that combines the **dimension graph** (one node
per combination of keys) with the **series graph** (one node per series). The
audience, or the presenter, drills down from the Total series one
disaggregation at a time. It looks like the animated graph walk
([GRAPH-WALK-ANIMATION.md](GRAPH-WALK-ANIMATION.md)), but clicks drive it
instead of fragments.

Linked from [NARRATIVE.md](NARRATIVE.md).

## Status: built

`graph_explore()` in `R/graph-explore.R`, with the front end in
`resources/graph-explore/`. It's on its own slide after *Exploring data with
graphs*, with the two dimension graph slides moved from Part 3 to just before
it. Differences from the spec below:

- **Collapse instead of reset.** Right-clicking a node collapses its
  children: they shrink back into it while their edges retract. Groups
  hanging off removed nodes go too, and shared series stay while another
  path reaches them. Right-clicking Total resets. There is no reset control.
- **Edges are coloured by the variable they add** (`constraint_colours`, one
  per chain: teal Purpose, magenta State / Region), in the series graph, the
  menu chips, the series pane headings and the inset.
- **Time plots** have free scales, each with a small y-axis over its own data
  range. No means are shown.
- **Inset** is a strip along the bottom of the graph pane, beside the path
  taken and a count of series drawn. A corner box collided with the deepest
  row.
- **Wide rows** tilt their labels and pack nodes tightly, instead of scaling
  the graph layer. Victoria has 21 regions, so groups over 13 show 12 and a
  `+k more` chip.
- **Labels**: a node is labelled by the value its first group added (states
  shortened by `labels = state_abbreviations`); the full name shows on hover
  and in the series pane.
- **Script**: `variable ~ parent`, as in `graph_walk()`. The shared-descendant
  ending needs Holiday drawn first, so the slide uses five clicks:
  `State ~ Total, Region ~ State == "Victoria", Purpose ~ Total,
  State ~ Purpose == "Holiday", Purpose ~ State == "Victoria"`.
  Stepping a fragment back rebuilds the state from the earlier clicks.
- **Series pane** shows only the last chosen group.
- **Not done**: the shared pieces of `graph-walk.js` aren't factored into a
  common file yet. The explorer uses its own `gx-` classes, because both
  stylesheets load in the deck.

## Why

- The dimension graph slides show *which* disaggregations exist. The series
  graph shows *what* they produce. The explorer links the two: every series
  sits at one dimension-graph node, and that node's children are the menu of
  "what can I disaggregate by next?" (the interactive drill-down idea in
  paper-graph-coherency `_dev/NUGGETS.md`, "Dimension graph").
- The full series graph is too big to draw (425 series for tourism
  `Purpose * (State / Region)`, thousands for fpp3). The explorer only draws
  the series you ask for, so it scales to any structure.
- It replaces the visNetwork "click to highlight" behaviour on *Exploring data
  with graphs*, which didn't work, with something that does.

## Layout

The same stage as the graph walk (`.gw-stage`), so the two read as one design:

```
+------------------------------------------------------------------+
| band: Purpose * (State / Region)      (active variable underlined)|
+-----------------------------+------------------------------------+
| series pane                 | graph pane                         |
|                             |                                    |
| [swatch] VIC  · State       |              (Total)               |
| ~~~~~~~~~~~~~~~~~~~~~~~~~~~ |             /       \              |
| (parent, full width)        |       (Purpose)    ((VIC))  <- halo|
|                             |                     / | \          |
| Melbourne  Ballarat  ...    |               [Region] [Purpose]   |
| ~~~~~~~~   ~~~~~~~~         |                 menu chips         |
| (children, small multiples) |                                    |
|                             |  +-----------------+               |
|                             |  | dimension graph |  inset        |
|                             |  +-----------------+               |
+-----------------------------+------------------------------------+
```

- **Band** (top, `#BFBFBF`, monospace): the structure formula, as in
  `.gw-band`. When a dimension is chosen, its variable is underlined in the
  colour of the new depth, as the walk does with `gw-term.gw-active`.
- **Series pane** (left): the focused series drawn full width (`.gw-head` +
  90px sparkline). Below it, the children of the last chosen disaggregation
  as small multiples (`.gw-cells`), each with a depth swatch and its label.
  This is the walk's series pane unchanged.
- **Graph pane** (right, `#E5E5E5`): the explored part of the series graph,
  laid out top-down by depth with the depth palette (`level_colours`).
- **Dimension graph inset** (bottom corner of the graph pane): the small Hasse
  diagram from *The dimension graph* slide (Purpose steps down-left,
  State / Region down-right). The focused series' dimension node is filled.
  Its out-edges are drawn in ink, because they are exactly the options in the
  menu. Everything else is grey. This makes the link between the two graphs
  explicit.

## Interaction

The state is a **focus** (one series) and the set of **expanded groups**
(series, variable) pairs.

1. **Start.** Only the Total node is shown, with the halo, and its series
   fills the series pane. The inset highlights the `∅` dimension node.
2. **Click a node → dimension menu.** Chips fan out under the clicked node,
   one per child of its dimension-graph node (`next_dims()` in
   `R/graph-walk.R`), e.g. `Purpose (4)` and `State (8)` under Total. The
   count is the number of series that choice would add. In the inset, the
   chips' edges are emphasised.
3. **Click a chip → disaggregate.** The chips go away and the children grow
   out of the parent (the walk's enter transition). The parent becomes the
   **focus**: it gets the pulsing halo (`.gw-halo`, the walk's "expanding"
   state) and is drawn full width at the top of the series pane, with its new
   children below. The band underlines the variable.
4. **Click a child → repeat.** That child shows its own menu (step 2).
   Choosing a dimension makes it the focus (step 3). Previously expanded
   groups stay in the graph, so the graph records the path taken.
5. **Click any visible node** to bring up its menu again, including ancestors.
   This is how you go back up or branch sideways. Choosing a dimension that is
   already expanded just refocuses that group (no duplicate children).
6. **Leaves.** A node with no remaining dimensions shows a `no further split`
   tag instead of a menu (the walk's `.gw-tag`).
7. **Reset.** A small reset control in the graph pane's corner returns to
   step 1. Escape also closes an open menu.

### Shared descendants (it's a DAG)

In a grouped structure the same series is reached by different paths. For
example, `Holiday & VIC` is reached from Holiday by State and from VIC by
Purpose. Nodes are identified by their key values (the walk's `.id`, e.g.
`Holiday|VIC|NA`). So when the second path reaches an existing node, the
explorer **adds an edge** to it instead of a duplicate node, and the node
keeps its position. This is where the series graph visibly becomes a DAG, so
it's worth a beat in the talk.

### What the explorer shows about the two graphs

- A dimension chip is one edge of the dimension graph, and clicking it
  creates one disaggregation group (B-arc) in the series graph.
- The chips available depend only on the dimension node, not on which series
  you're at. Every State has the same `Region` / `Purpose` menu.
- Nested chains only offer the next step: `Region` only appears once `State`
  is fixed (out-degree 1 along a nested chain).

## Layout rules

- **Stable positions.** Once placed, a node only moves when the layout
  reflows to make room, and it moves with the walk's `.7s` transitions. Use
  the walk's layered layout (each group centred under its parent, then groups
  push apart). Never use a force layout.
- **Depth** is the number of keys applied (`.depth` in `walk_series()`), so a
  series reached by two paths still has one depth.
- **Wide groups.** Cap the visible children per group, as the series pane
  already does. The largest tourism group is about 13 regions, which fits. For
  larger structures (fpp3 countries), show the first *n* and a `+k more` chip
  that expands the group into a scrollable strip.
- **Fit.** When the explored graph outgrows the pane, scale the whole graph
  layer to fit (`transform: scale`, animated), not individual nodes.

## Data contract (R)

`graph_explore(data, value, structure)` in a new `R/graph-explore.R`, which
reuses the internals of `R/graph-walk.R`:

- `walk_series(data, value)` gives one row per series: key values (NA when
  aggregated), `.depth`, `.id` and the values. Downsample with
  `block_range()` so the payload stays small.
- `structure_chains(structure)` and `next_dims()` give the dimension graph.
  Emit its nodes (sets of applied variables), Hasse edges and fixed (x, y)
  coordinates for the inset. These are the same coordinates as the
  dimension graph slides, so the inset matches them exactly.
- Children are *not* precomputed per series. The JS finds them by filtering
  on key values, like `walk_children()`, so any path through the structure
  works.
- Emit through `graph_widget()` with a new class, `graph-explore`, and no
  steps.

For tourism `Purpose * (State / Region)` this is 425 series × 80 quarters,
which is small enough to embed raw.

## Front end

- `resources/graph-explore/graph-explore.{js,css}`. Factor the shared pieces
  out of `graph-walk.js` (`el`, `svgEl`, sparkline drawing, band, series pane,
  node and edge drawing, layered layout) into `resources/graph-common.js`
  instead of copying them.
- `render(state)` stays a pure function of `{ focus, expanded, menu }`, as in
  the walk, and click handlers only update the state. This keeps transitions
  identical to the walk and makes a scripted demo trivial (below).
- **Reveal.** Clicks must not change slide. Stop keyboard events from
  propagating while a menu is open, and don't bind arrow keys. Keep the
  widget's state when leaving and returning to the slide, and reset it with
  the reset control only.

### Scripted mode (for presenting)

Live clicking is risky on stage. Add an optional `script` argument: a list of
clicks such as `list(Total ~ State, VIC ~ Region, VIC ~ Purpose)`. Each click
becomes a `.graph-explore-step` fragment, so the presenter can advance with
the clicker and still click freely in between. The scripted path ends on
`VIC ~ Purpose` to show the shared-descendant edge.

## Where it goes in the talk

Options, in order of preference:

1. **Replace the graph on *Exploring data with graphs*** (Part 2). The
   vocabulary callout (parents, children, ancestors, descendants, paths,
   graph search) is exactly what the explorer acts out. It uses tourism
   `Purpose * (State / Region)` rather than `State / Region` alone, so the
   menu has a real choice. This would mean the dimension graph is introduced
   here, and the two *The dimension graph* slides move from Part 3 to just
   before it.
2. **After the two dimension graph slides** (Part 3), as a third slide:
   "explore the series graph through the dimension graph". This keeps Part 2
   unchanged, but adds a slide to the longest part.
3. **Standalone** page or Artifact linked from *Useful links*, using fpp3
   pageviews so it shows a structure too large to draw.

## Open questions

- Option 1 or 2 for placement. Option 1 tells the better story ("graphs give a
  vocabulary for navigating"), but it moves the dimension graph earlier.
- Should edges be coloured by the variable they add (`constraint_colours`:
  teal Purpose, magenta State / Region)? This would tie the series graph to
  the inset's edges, but the dimension graph slides are deliberately
  colourless and Part 2 uses those colours for constraints. Default: grey
  edges, with the band underline doing the job.
- Should collapsing a group be possible (click its chip again)? Default: no.
  Reset is simpler to explain.
- The series pane shows one group at a time. Should it show *every* group
  under the focus (e.g. VIC by Region and VIC by Purpose, stacked)? Default:
  only the last chosen group, to match the walk.
