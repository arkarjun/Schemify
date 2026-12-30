# Schemify

**An Open Source Schematization Tool by Geominds**

Schemify turns real-world GeoJSON data into clean, schematic maps — the kind of simplified,
straight-line, angle-snapped look you see on subway and transit maps — directly in your browser.
No server, no build step, no install: it's a single HTML file.

🔗 **Live demo:** https://arkarjun.github.io/Schemify/ (also at https://labs.geominds.in/schemify)
📦 **Source:** https://github.com/arkarjun/Schemify
📖 **Tutorial:** [TUTORIAL.md](./TUTORIAL.md) — a full walkthrough of every feature, also linked from
the in-app header, footer, and Help section.

## What it does

1. **Data, then Shape** — A two-step start screen. Step 1: upload or paste a GeoJSON file (points,
   lines, and/or polygons), load a built-in sample, or fetch a real metro/subway network by city
   (via the [Organic Maps Subway Validator](https://cdn.organicmaps.app/subway/), built on
   OpenStreetMap data). Step 2: simplify tolerance, straightening strength, minimum segment length,
   angle snapping (45° octilinear, 90° orthogonal, or off), and the topology/dedupe/bundling
   controls below — the same idea behind classic transit-map schematization. Splitting Data and
   Shape into their own steps gives the growing list of Shape controls the full width and height of
   the modal instead of competing with the Data column for space. The same Shape controls reappear
   in a standalone Shape section on the left rail, so you can keep tuning them after data is loaded
   without reopening the modal. **Back**/**Next** move between the two steps; **Done** on step 2
   confirms you're finished and moves to the map, rather than the modal disappearing on its own the
   moment data loads.
2. **Style & layers** — One of three tabs (alongside Shape and Help) in the same left-rail drawer,
   rather than a separate panel of its own. Each layer row shows its color, visibility, and (for
   lines/polygons) opacity inline, so common adjustments don't require expanding it; expand for
   line width, dash pattern, fill opacity (with a quick Transparent toggle for outline-only
   rendering), junction/station dot visibility/radius/shape, layer draw order, and canvas
   background. A central **Node style** control sets one marker size for every layer at once (handy
   for shrinking markers on dense networks), with a per-layer "Custom size for this layer" opt-out
   for anything that needs its own — the same inherit-or-override pattern as the central Label style
   below. A **Match line colour for snapped stations** toggle (on by default, next to it) recolors
   a station marker to match the line it's snapped onto instead of its own layer color — useful when
   stations were loaded as a separate point layer and ended up with an unrelated color; stations not
   snapped to any line keep their own color regardless. Colors open a small in-page picker (preset
   swatches, a hex field, and the OS/browser picker as a fallback for exact values) instead of
   jumping straight to a native color dialog. Import a QGIS `.qml` layer style to bring in
   color/width/dash from an existing QGIS project, or import/export Schemify's own style as a JSON
   preset (an info icon next to those buttons explains the file format). Cmd/Ctrl+Z and Cmd/Ctrl+Y
   undo/redo style, label, shape, and layer-order edits. Every slider/checkbox's longer explanation
   is collapsed behind a small **(i)** button right on the same line as the option it explains
   (right-aligned) — click to expand, click again to collapse — so the controls themselves don't
   get pushed into a scroll by their own descriptions.
3. **Label / text styling** — Per layer: bold/italic/underline, a QGIS-style buffer (halo) with
   configurable width and color, text color, and a font picker across five categories
   (Sans-serif/Serif/Script/Display/Monospace). Each is led by an open-source font with native
   Malayalam support, backed by Noto per-script fallbacks for other Indian scripts. Sans-serif,
   Serif, Script, and Display use Manjari, Rachana, Chilanka, and Keraleeyam from
   [Swathanthra Malayalam Computing (SMC)](https://smc.org.in/); Monospace uses
   [JetBrains Mono](https://www.jetbrains.com/lp/mono/). See the in-app About panel for full credits.
   A **Rotate labels along line** toggle (on by default) angles a label to match the line it sits
   on instead of always drawing it flat, closer to how printed transit maps set station names;
   labels with no line to follow (isolated points) stay flat automatically.
4. **Pan / Select / Text tools** — A floating toolbar on the schematic panel switches between
   panning the map (default), selecting a layer or a single segment to style it, and clicking an
   existing label with the Text tool to jump straight to that layer's text styling.

Two sample datasets (a small transit network, and a mixed polygons/line/points map) are built in
so you can try it without a file of your own.

## Usage

Just open `index.html` in a browser — locally or via GitHub Pages. There's nothing to build or
install.

1. On first load (or anytime via the **Data & Shape** icon on the left rail) you land on a
   two-step start screen. Step 1: upload a file, paste GeoJSON, load a sample, or fetch a city's
   metro network. Step 2 (**Next**): tune simplification, straightening strength, angle-snap mode,
   and the topology/dedupe/bundling controls. The same Shape controls reappear in the left rail's
   **Shape** section once the start screen is closed, so reopening it always starts back at step 1.
2. Click **Style & layers** on the left rail — a labeled chip alongside Data, Shape, and Help, not
   just a hover-only icon — to open the same left drawer on its Style tab: color each layer,
   reorder them, set a background, import a QGIS `.qml` style, or import/export a JSON style
   preset. Selecting a layer or segment on the map switches the drawer to this tab automatically.
3. On the schematic panel, use the floating toolbar over the map: zoom in/out, then **Pan /
   Select / Text**. Pan moves around, Select clicks a line, station, or a single stretch between
   two points to style it, and Text clicks an existing label to edit its bold/italic/underline,
   buffer, color, and font.
4. Use the SVG/PNG buttons in the schematic panel's header to export the result, or
   **Export style** to save your styling as a reusable JSON preset.
5. The schematic panel's header also holds **Sync zoom** (pan/zoom both panels together) and
   **Reset view** (snap both back to full extent).
6. Switch how the raw/original map is shown with the icon group in that same header — **Inset**
   (default, a small mini-map over the schematic — click its × icon to close it, or its expand
   icon to view it full screen), **Split** (stacked top/bottom), or **Full** (schematic only).
7. Use **Report a bug** / **Request a feature** in the footer to open a prefilled GitHub issue
   (basic diagnostics included automatically; your map data is never sent).

## How the schematization works

- **Simplify:** each line/polygon ring is reduced with Douglas–Peucker simplification.
- **Graph:** shared coordinates (e.g. line intersections) are snapped together into common nodes
  so topology is preserved. A station recorded a few metres beside its line, rather than exactly on
  it (routine in GTFS/OSM exports), is always snapped onto the nearest line within a small fixed
  distance regardless of any slider — otherwise it would never become a graph vertex, and the
  straightening pass below only moves nodes that are actually part of the graph, leaving it pinned
  in its original spot while the line straightens out from under it. An optional **Cross-route
  merge tolerance** Shape control (0m by default, off) additionally merges nearby-but-not-exactly-
  coincident points from independently digitized routes, and extends that same station-to-line snap
  further for stops recorded well off the line — useful for raw route-level data where two routes
  on the same street weren't digitized as sharing coordinates. Leave at 0m for already-clean data
  (like the built-in city feeds); higher values trade some risk of merging two genuinely distinct
  nearby stations for a connected, less messy graph. A **Diagnostics** badge on the schematic
  panel's header shows up whenever this control actually changes something — how many node clusters
  were merged, how many stops got snapped onto a line, and how many of those landed close enough to
  the tolerance ceiling to be worth a second look; click it for the breakdown.
- **Dedupe:** real transit exports often carry the same physical line twice as separate
  features &mdash; GTFS shape_id variants, or an OSM route relation split into inbound/outbound
  ways &mdash; which is usually the actual cause of "too many overlapping lines," not a topology
  gap. An opt-in **Merge duplicate routes** Shape control (0m by default, off; real-world duplicate
  routes are usually only a few metres apart, so the slider reads in absolute metres rather than a
  percentage of the map's size) groups line features by a property you pick (defaulting to `ref`
  when present, since a route's name can vary by direction while its ref usually doesn't, falling
  back to `name`), and within each group, merges any two whose entire length tracks the other
  closely enough &mdash; keeping the more detailed one and discarding the other outright, not just
  visually offsetting them apart, so the legend, styling, and edge-sharing counts all reflect the
  merge, not only the drawing. It checks the *worst* point along the shorter line, not an average,
  specifically so two genuine branches of the same line (sharing a ref but parting ways toward
  different terminals) don't get wrongly merged just because they start out close together.
- **Straighten:** edge angles are snapped to the nearest allowed direction (45° or 90°
  increments), then node positions are relaxed iteratively so edges align to their snapped
  angles while staying connected.
- **Declutter:** a light overlap-resolution pass nudges nearby unconnected nodes apart, and labels are
  placed with their own collision-avoidance pass — each label tries a handful of positions around its
  station/line and picks whichever overlaps other labels and markers the least, instead of a single
  fixed offset. In dense networks, use the **Show/Hide all station labels** button (next to the
  **Rotate labels along line** toggle in the central Label style panel) to toggle every point
  layer's label at once rather than opening each station individually. A **Bundle interchange
  markers** option (on by default, in the central Node style panel) draws one combined marker split
  into a colored wedge per line at a shared junction, instead of each line stacking its own
  overlapping dot on top of the others.

This is a fast heuristic, not a constraint solver. Edges are snapped to the nearest allowed angle
independently at first, which can leave two edges at the same busy junction wanting the same
direction — a dedicated pass then reassigns the colliding edges at any junction with 3+ connections
to the nearest still-free angle slot before positions are relaxed, so junctions land on consistent,
non-overlapping angles in the common case. It's still a local heuristic rather than a global
optimizer, so a junction with more connections than available angle slots (e.g. 5+ lines meeting
under 90° snapping, which only has 4 directions) can't fully resolve and may still land a touch
off-grid. A future version may explore a proper optimization-based layout for those cases.

**Routes sharing a corridor** no longer have to render as one overlapping line. Schemify merges
nearby stops/vertices from independently-digitized routes and snaps standalone stations onto a
nearby line (the Cross-route merge tolerance control above), and an opt-in **Bundle shared
corridors** Shape checkbox (off by default) draws each route sharing an edge as its own offset
parallel line instead, spaced by stroke width so thicker lines get more room. Edges are grouped
into corridor clusters first, so a route's lane stays fixed for the whole physically-connected
stretch it's part of — its offset only moves where it actually joins or leaves a corridor, not
because some other route nearby did. The same checkbox also covers routes that were never merged
into shared nodes at all: two lines that simply run close and near-parallel for a sustained stretch
get bundled into the same lane system too, detected independently of the node graph so it can't
disturb topology, snapping, or duplicate-route matching. Where a route enters or leaves either kind
of bundle mid-route, a short curved fillet through the junction's true position eases the lane
change instead of showing a sharp kink. It's still a first-cut approach — each shared stretch is
offset independently rather than through a full curve-smoothed bundling solver, so a genuine bend
in the corridor itself (as opposed to its start/end) can show a small facet rather than a smooth
curve. (Feedback from a working transit cartographer, July 2026.)

**Equidistant nodes** (Shape, off by default) ignores real-world distance between stops entirely and
spaces every one the same schematic distance apart — closer to a classic hand-drawn diagram (think
the Vignelli-era NYC subway map) than a geographically-proportional schematic. Angle snapping,
junction resolution, and overlap spacing all still run on top of it unchanged.

**Label orientation** (central Label style, and per-layer) replaced the old "Rotate labels along
line" on/off toggle with four explicit modes: Horizontal (the default), Follow line angle (a label
angles to match the line it's on, falling back to horizontal with nothing to follow), Vertical, and
Inclined. The last two force every label to one fixed angle regardless of the line underneath it,
for when a busy map reads better with one consistent label style than with each one following its
own line.

**Split view** turns the schematic panel into a set of straight per-route line diagrams — the kind
of single-line station listing a transit agency publishes for one line at a time — instead of the
geographic octilinear map. Switch between them with the **Map View** dropdown in the schematic
panel's header (Geographically orientated / Split Straight Lines); a control bar appears with a
"Group by" dropdown (populated from whatever properties the loaded data has — when several route
geometries share one group's value, most often the same line exported once per direction, only the
single most detailed one is kept as that group's line, so a directional duplicate never shows up as
a second overlapping row), a Horizontal/Vertical orientation switch (default Horizontal — Vertical
arranges lines as side-by-side columns instead of stacked rows), a Label orientation switch
(independent of the main map's, defaulting to Horizontal), and a Lines dropdown to filter which
routes are shown (reads "All", the one line's name when exactly one is selected, or "Multiple" when
more than one but not all are). Stations are spaced evenly by count
rather than by real distance (a ladder diagram, not a scaled-down map), with the gap between stops
and the thickness of each row both sized off the longest label actually on screen so text never
overlaps regardless of how the orientation controls are set. It works entirely off each route's own
topology (which stop comes after which), so it never touches the main map's data or layout —
switching it on and back off leaves everything else exactly as it was. A route with no recognizable
named stops falls back to showing every digitized vertex as an unlabeled tick, and a line missing
the chosen grouping property lands in one shared "Ungrouped" row rather than being
dropped.

Sustained-parallelism bundling, junction fillets, and importance-ordered label placement (further
up this README) took inspiration from reviewing [Portolan](https://github.com/alexwohlbruck/portolan),
an open-source GTFS-to-schematic-map pipeline, to see what approaches were worth adapting for
Schemify's own architecture. Split view's "one row per line" idea was likewise prompted by
[legible-cities](https://github.com/richc117/legible-cities) (OpenSchematicMaps), another open-source
GTFS schematic-map/animation pipeline, whose player has its own "Linear" view unfolding a network
into one sortable row per line — Schemify's version is built independently on top of its own topology
model, with its own grouping-by-attribute and multi-select controls, but the idea of offering a
line-diagram view alongside the geographic schematic came from seeing it there first.

## Status / roadmap

- [x] GeoJSON → schematic map generation (points, lines, polygons)
- [x] Per-layer styling (color, width, dash, opacity, nodes, labels, order, background)
- [x] Per-segment style overrides (style a single stretch between two points)
- [x] Style export/import as JSON presets
- [x] Import QGIS `.qml` layer styles (best-effort, single-symbol renderers)
- [x] SVG and PNG export
- [x] Synced pan/zoom between the two panels
- [x] Fetch real metro/subway networks by city (Organic Maps / OpenStreetMap)
- [x] Inset / split / full map layout modes
- [x] Shape controls available both in the Data modal and a standalone left-rail section
- [x] Style & layers panel: one tab in the same left-rail drawer as Shape and Help, instead of a
      separate right-hand panel — one drawer, one set of open/close rules to learn
- [x] Explicit Pan / Select / Text floating toolbar on the schematic panel, with zoom controls
- [x] Label text styling: bold/italic/underline, buffer/halo, color, multi-script font picker with
      live preview
- [x] Report a bug / Request a feature footer links (prefilled GitHub issue, with diagnostics)
- [x] Non-abrupt Data modal flow with explicit Back/Next/Done navigation (two-step wizard)
- [x] Sync zoom / Reset view / layout switch consolidated into the schematic panel's own header
- [x] Accessibility pass: keyboard-operable dropzone, ARIA labels and pressed-states on icon-only
      controls, accessible SVG names, visible focus rings
- [x] Collision-avoidance label placement, plus bulk show/hide for station labels (fixes label
      clutter/overlap in dense networks)
- [x] Left rail icons are labeled chips (icon + always-visible vertical text, both rotated 270°
      so the label reads bottom-to-top with the icon sitting right at the start of the text) rather
      than icon-only buttons with a hover tooltip, and Shape/Style & layers/Help share one drawer
      that switches tabs instead of two separate drawers opening on different sides
- [x] Central label style with per-layer opt-out (style every label at once, or customize one
      layer without affecting the rest)
- [x] Topology inference from raw route data: opt-in tolerance-based merging of nearby
      stops/vertices, plus snapping standalone stations onto a nearby line instead of leaving
      them floating disconnected
- [x] Undo/redo (Cmd/Ctrl+Z, Cmd/Ctrl+Y) for style, label, shape, and layer-order edits
- [x] Custom in-page color picker (preset swatches + hex, closes on outside click or Escape) in
      place of the native color input, with the OS/browser picker still available as a fallback
      for exact values
- [x] Quick "Transparent" toggle next to a polygon layer's fill opacity slider
- [x] Compact layer rows: color, visibility, and opacity adjustable inline without expanding
- [x] Diagnostics badge on the schematic panel: surfaces how many nodes were merged or stops
      snapped by the Cross-route merge tolerance control, and flags merges landing close to the
      tolerance ceiling, without opening a separate panel
- [x] Section-level error isolation: a rendering fault in one layer's style panel or in the
      schematic pipeline falls back to an inline message instead of taking the rest of the app down
- [x] Junction angle-quality pass: reassigns colliding edge angles at 3+-connection junctions to
      the nearest free angle slot before positions are relaxed, instead of leaving each edge's
      angle chosen independently
- [x] Route bundling (opt-in): shared corridors render as offset parallel lines, one lane per
      route, spaced by stroke width, instead of one overlapping line, with lane assignment kept
      stable across a whole corridor cluster instead of re-centering wherever a route joins or leaves
- [x] Rotate labels along line (on by default): station and line labels angle to match the line
      they're on, with a proper rotated-rectangle collision test so angled labels don't falsely
      flag each other as overlapping the way a flat bounding-box check would
- [x] Merge duplicate routes (opt-in): line features sharing a matching property (ref/name) and
      tracking each other closely enough (in absolute metres, not a percentage of the map) are
      merged into one, discarding the less-detailed duplicate outright rather than just offsetting
      it visually
- [x] Central Node style with per-layer opt-out (one control shrinks/grows every marker at once,
      or override a single layer), mirroring the central Label style pattern
- [x] Always-on station-to-line snapping: a station recorded a few metres beside its line is always
      linked onto it within a small fixed distance, so it moves with the line when it straightens
      instead of requiring the Cross-route merge tolerance slider to be raised first
- [x] Bundled interchange markers (opt-in, on by default): a shared junction draws one marker split
      into a colored wedge per line instead of stacking a separate overlapping dot for each
- [x] Two-step Data modal: Data and Shape are now separate steps with Back/Next/Done, instead of a
      single two-column screen where Shape's growing list of controls could scroll out of view
- [x] Topology repair now runs before simplification, not after: duplicate-route matching,
      cross-route node merging, and station-to-line snapping all compare against the true digitized
      geometry, then simplification runs last and protects any junction or newly-snapped station
      from being simplified away. Previously simplification ran first, so at city scale (where the
      default Simplify tolerance is hundreds of metres in absolute terms) two genuinely-close
      routes or a station a few metres off its line could measure as hundreds of metres apart,
      defeating even a generous tolerance setting.
- [x] Grid-bucketed overlap resolution: the declutter pass that nudges nearby unconnected nodes
      apart now only checks nodes in nearby grid cells instead of every pair in the whole network,
      turning an all-pairs O(n²) check into roughly linear — measured at a ~4x speedup on a
      London-scale network (~10,000+ features) with identical results, no change on smaller networks
- [x] Label size slider now goes down to 4px (was 8px), for dense networks where even the smallest
      previous size still overlapped neighboring labels
- [x] Match line colour for snapped stations (on by default, in the central Node style panel):
      colors a station marker to match the line it's snapped onto instead of its own layer color
- [x] Minimap close control is a dedicated × icon instead of an eye/hide toggle, with a matching
      restore icon once it's closed
- [x] Every slider/checkbox's explanatory text collapses behind a small (i) info button
      (click to expand/collapse), so the Shape and Style & layers panels' actual controls don't get
      pushed into a scroll of their own by the descriptions. The button sits right on the same line
      as the option it explains, right-aligned — embedded in that option's row when it's a
      recognizable one (a slider/checkbox line, or an accordion section header for hints describing
      a whole section), floated to the row's right edge for the plain text-label rows in the Shape
      drawer, and linked to its hint via `aria-controls` either way so the pairing is explicit for
      assistive tech too, not just visual proximity
- [x] Importance-ordered label placement: labels are placed busiest-junction-first (by graph degree)
      rather than in feature/layer draw order, so a high-connectivity interchange gets first pick of
      a clean position instead of losing it to whichever minor stop happened to load first
- [x] Geometry-quality regression checks (test-only, no UI): every build is now checked for same-route
      self-intersections (a line's own path crossing itself, which should never happen) and junction
      angle-slot collisions (edges landing on the same snapped angle after the resolver already tried
      to fix it) — surfaces regressions and confirms known limitations like the angle-slot one above
      are measurable, without changing what's rendered
- [x] Sustained-parallelism corridor bundling (opt-in, part of Bundle shared corridors): two routes
      that run close and near-parallel for a genuinely sustained stretch — without ever sharing a
      digitized point — now get offset into parallel lanes too, the same way routes that already
      share an edge do. This runs as an independent detection stage on top of the existing shared-edge
      bundler (a momentary near-miss between two otherwise-unrelated routes is deliberately not
      treated as a corridor), so the two mechanisms coexist without interfering.
- [x] Junction fillets at corridor forks (opt-in, part of Bundle shared corridors): where a
      sustained-parallelism corridor bundle above begins or ends mid-route, the lateral offset now
      eases in/out through a short curve through the junction's true position, instead of the two
      straight offset segments meeting at a visible kink
- [x] Equidistant nodes (opt-in Shape checkbox): spaces every stop the same schematic distance apart
      instead of scaling by real-world distance, for a hand-drawn-diagram look
- [x] Label orientation (central Label style, plus per-layer override): the old "Rotate labels along
      line" on/off toggle is now a four-way choice — Horizontal (default), Follow line angle,
      Vertical, or Inclined — so a busy map can force one consistent label angle instead of one per line
- [x] Split view: an alternate schematic-panel mode that renders each route (or group of routes
      sharing an attribute value, e.g. inbound/outbound of one line) as its own straight line diagram
      with evenly-spaced, by-count station ticks, independent of the geographic layout. Configurable
      grouping attribute, Horizontal/Vertical orientation, its own Label orientation control, and a
      multi-select Lines filter to compare just a subset of routes at a time
- [ ] Full optimization-based (non-heuristic) angle solving, for junctions with more connections
      than available angle slots
- [ ] Curve-smoothed route bundling through corridor bends (current version offsets each shared
      segment independently, which can show a small facet at a genuine bend in the corridor; the
      new junction fillets above smooth a corridor's entry/exit points but not bends within it)
- [ ] Segment-length equalization: the solver currently only enforces a minimum edge length, not
      even spacing between stations
- [ ] Saving/loading full map projects (data + style together)
- [ ] Broader city coverage for the network-fetch picker (currently ~45 curated cities; paste
      any direct GeoJSON URL to fetch others)
- [ ] Fuller topology diagnostics: flag structurally-suspicious merges by name similarity, not
      just merge distance

Issues and PRs welcome.

## About

Built by [Ark Arjun](https://arkives.in) for [Geominds](https://geominds.in), released as open
source under the MIT license. The Schemify logo is also designed by
[Ark Arjun](https://arkives.in). See the in-app **About** panel (footer link) for the same
information plus data attribution.

Label fonts — Sans-serif, Serif, Script, and Display — are Manjari, Rachana, Chilanka, and
Keraleeyam by [Swathanthra Malayalam Computing (SMC)](https://smc.org.in/); Monospace is
[JetBrains Mono](https://www.jetbrains.com/lp/mono/) by JetBrains. All are SIL Open Font License.

Built with [Claude](https://claude.com).

## License

MIT — see [LICENSE](./LICENSE). © Geominds, with contributions from Ark Arjun.
