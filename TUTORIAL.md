# Schemify Tutorial

A walkthrough of every feature in Schemify, in the order you'll actually meet them: load data, shape
it, style it, view it, and export it. If you just want a quick reference for one control, use the
headings below to jump straight to it — every control in the app is covered somewhere in here.

This tutorial describes the app as it stands; the in-app **?** Help section and the (i) info buttons
next to individual controls give shorter, in-context reminders of the same things.

---

## 1. Getting your data in

Schemify opens on a two-step **Data → Shape** wizard.

### Step 1 — Data

You have four ways to get a GeoJSON network into the tool:

- **Click to upload** or drag a `.geojson` / `.json` file onto the dropzone.
- **Load transit sample** / **Load mixed sample** — two built-in example datasets, useful for trying
  the tool before bringing your own data.
- **Or paste GeoJSON text** — expand this and paste raw GeoJSON into the text box, then **Parse pasted
  JSON**.
- **Or fetch a real metro network by city** — search a city (e.g. "London", "Mumbai") from the list,
  which pulls real transit network data from the [Organic Maps Subway
  Validator](https://cdn.organicmaps.app/subway/) (OpenStreetMap data), or paste a direct GeoJSON URL
  into the fallback field if the city search doesn't have your network or the cross-origin fetch fails
  on your network.

Click **Next →** once data is loaded to move to the Shape step (or **← Back** to return to Data later
— both steps stay editable from the left rail after you close the wizard, see §3).

### Step 2 — Shape

This is where the raw geometry becomes a schematic layout. Every control here also lives in the
**◆ Shape** section of the left rail after the wizard closes, so you can keep adjusting it later.

- **Angle snapping** — the core schematization mode:
  - *Octilinear (45°)* — the classic transit-map look (lines run only at 0/45/90/135°, like the London
    Underground or NYC Subway diagrams). Default.
  - *Orthogonal (90°)* — a blockier, circuit-board look (lines run only horizontally/vertically).
  - *Off* — simplifies geometry but keeps the real angles between points.
- **Simplify tolerance** — how aggressively point-heavy geometry is thinned out (Douglas–Peucker
  simplification) before schematizing. Higher = fewer points, blockier shapes.
- **Straightening strength** — how many relaxation iterations pull nodes onto the snapped grid. Higher
  = straighter, more rigid layout; lower stays closer to the real shape.
- **Minimum segment length** — a floor on how short any drawn segment can be, as a fraction of the
  network's average segment length. Higher = fewer tiny, cluttered segments.
- **Cross-route merge tolerance** — merges nearby points from *different* routes that don't share exact
  coordinates (common when routes were digitized independently). Leave at 0% for already-clean data;
  raising it further extends how far a standalone station can be from a line and still get snapped onto
  it (stations always get a small fixed snap regardless of this slider, so they move with the line when
  it straightens).
- **Merge duplicate routes** + **Match by** — merges two line features into one when they share the
  chosen property's value (the "Match by" dropdown, populated from your data's own properties — `ref`
  is preferred if present, then `name`) and track each other closely within the slider's distance (in
  metres, not a percentage). Useful for GTFS shape variants or OSM routes split by direction that would
  otherwise draw as two overlapping lines. The more detailed of the two is kept; 0 m (default) is off.
- **Bundle shared corridors** — when two or more routes run the same stretch, draws them as offset
  parallel lines (spaced by stroke width) instead of one overlapping line, whether they share exact
  digitized points *or* just happen to run close and parallel for a sustained stretch. A route's lane
  stays fixed for the whole physically-connected stretch it's part of, and a short curved fillet eases
  the transition wherever a bundle begins or ends mid-route, instead of a visible kink. Off by default.
- **Equidistant nodes** — spaces every stop the same schematic distance apart, ignoring real-world
  distance between them, closer to a classic hand-drawn diagram (think the Vignelli-era NYC subway map)
  than a geographically-proportional one. Angle snapping and overlap spacing still apply on top. Off by
  default.

---

## 2. The main screen layout

Once you close the wizard (✕ top-left of the modal, or it closes itself after Step 2), you land on the
main screen:

- **Left rail** (four icon chips, each toggling one drawer):
  - **↑ Data** — reopens the Data & Shape wizard.
  - **◆ Shape** — the same Shape controls from §1, in a persistent drawer instead of a modal.
  - **✎ Style** — the Style & Layers drawer (§4).
  - **? Help** — a short "how this works / why octilinear?" explainer.

  Only one drawer is open at a time; clicking an already-open rail icon closes it. Selecting a layer
  or segment on the schematic canvas automatically switches to and opens the Style drawer.

- **Two panels**, side by side (or stacked/full-screen — see §6): **Original** (your data, projected
  and simplified, but not yet schematized) on the left, **Schematic output** (the actual schematized
  map, or the line-diagram Split view) on the right.

- **Footer**: credits, a link to the [source on GitHub](https://github.com/arkarjun/Schemify), **Report
  a bug** / **Request a feature** (both open a prefilled GitHub issue — your map data is never sent,
  only basic diagnostics like browser and layer count), and **About** (project description, licensing,
  and font credits).

---

## 3. Style & Layers drawer (✎)

Opens as an accordion with five sections:

### Background
- **Canvas color** — the schematic panel's background color.
- **Dark preset** / **Light preset** — one-click theme swap for the canvas + default label color.

### Style preset
- **Export style** — downloads a JSON file with the canvas background, layer draw order, and every
  layer's full style (colors, widths, dash, node/label settings, segment overrides).
- **Import style** — re-applies a previously exported style file. Layers are matched by *name*, so a
  style exported from one dataset can be reused on another dataset with matching layer names.
- **ⓘ** next to these — explains the file format in more detail.

### Label style (central)
Applies to every layer that hasn't opted into its own custom label style (each layer's own Label group
has a "Custom style for this layer" toggle — see §5).

- **Show all station labels** — a bulk toggle that appears once you have point/station layers loaded,
  to switch every station's label on or off at once.
- **Label orientation** — four modes:
  - *Horizontal* (default) — every label drawn flat, regardless of the line beneath it.
  - *Follow line angle* — a label angles to match the line it's on (closer to how printed transit maps
    set station names), falling back to horizontal if there's no line to follow.
  - *Vertical* — every label forced to a fixed vertical angle.
  - *Inclined* — every label forced to a fixed diagonal angle.

  Horizontal/Vertical/Inclined are useful when a busy map reads better with one consistent label angle
  instead of each label following its own line's direction.
- **Size**, **Color**, **Style** (Bold/Italic/Underline), **Font** (Sans-serif, Serif, Script, Display,
  Monospace — full Unicode/Indic support), **Buffer width** + **Buffer color** (a halo/outline behind
  the text for readability over busy backgrounds).

### Node style (central)
Applies to every layer that hasn't switched on its own custom size.

- **Node size** — shrinks/grows every marker at once.
- **Bundle interchange markers** (on by default) — where two or more lines cross or terminate at the
  same point, draws one marker split into a colored wedge per line instead of stacking separate
  overlapping dots.
- **Match line colour for snapped stations** (on by default) — colors a station marker to match the
  line it's snapped onto, instead of its own layer color (useful when stations were loaded as separate
  point features with unrelated colors). Stations not snapped to any line keep their own color.

### Layers
The list of every loaded layer — click a layer here, or use the **Select** tool on the canvas (§6), to
select and expand its own style controls (§5). Selecting a single segment (a stretch between two
points) via the Select tool scopes styling to just that stretch.

---

## 4. Per-layer controls

Each row in the Layers list has, without expanding:

- A **visibility checkbox** (tinted to the layer's own color).
- A **color swatch** — click to open the color picker (preset swatches + hex, or the native OS/browser
  picker for exact values).
- The **layer name** — click to expand/collapse its full style options.
- An **opacity slider** (lines/polygons only), adjustable inline without expanding.
- A **geometry-type badge** (Point / LineString / Polygon, etc.).
- **▲ / ▼** — reorder this layer up/down in draw order.
- **▷ / ▽** — expand/collapse the row (same as clicking the name).

Expanding a row reveals up to four groups, depending on geometry type:

- **Selected segment** (only when you've clicked a specific stretch with the Select tool) — Color,
  Width, Dash, Opacity for just that stretch, plus **Reset to layer style** to discard the override.
- **Line style** (lines/polygons) — Width, Dash (Solid/Dashed/Dotted), Opacity, and for polygons a Fill
  opacity slider with a **Transparent** checkbox shortcut. **Import from QGIS (.qml)** does a
  best-effort read of a QGIS single-symbol layer style file.
- **Node / Station style** — Show/hide markers, a **Custom size for this layer** toggle (otherwise
  follows the central Node size), Radius, and Shape (Circle/Square).
- **Label** — Show/hide the label, a **Custom style for this layer** toggle (otherwise follows the
  central Label style), and — once Custom is on — the same Size/Color/Style/Font/Buffer/Label
  orientation controls as the central Label style section, scoped to just this layer.

---

## 5. The schematic panel: viewing and exporting

The schematic panel's header has, left to right:

- **Map View** dropdown — *Geographically orientated* (the normal schematic map) or *Split Straight
  Lines* (line-diagram view — see §7). This is the switch between "a map" and "a list of lines."
- **🔗 Sync zoom** — locks the Original and Schematic panels' pan/zoom together (on by default); click
  to let them zoom independently. Automatically disabled while Split view is on, since a line diagram
  has no geographic coordinates to stay in sync with.
- **↺ Reset view** — resets both panels to their full extent.
- **Layout switch** — three options for how the two panels share the screen:
  - **◓ Inset** (default) — Original panel as a small mini-map inset over the schematic.
  - **⬚ Split** — both panels stacked, Original on top.
  - **⬜ Full** — schematic panel only, full screen.
- **SVG** / **PNG** — download the current schematic output (whichever Map View mode is active) as a
  file.

The **Diagnostics** badge (next to the panel title) shows how many nodes were merged or stops snapped
by the topology-repair passes (Cross-route merge tolerance, always-on station snapping); click it for a
breakdown, and it turns amber if any merge landed close to its tolerance ceiling — worth a second look.

### Floating toolbar (on the schematic panel itself)
- **+ / −** — zoom in/out (or scroll/pinch on the panel).
- **✋ Pan** (default) — drag to move the view, scroll to zoom.
- **↖ Select** — click a line, station, or a single segment to select and style it (see §4).
- **T Text** — click an existing label directly to jump to its text style controls.

### The Original panel / inset
When in Inset layout, the Original mini-map has its own **✕ Close inset** and **⛶ Expand to full
screen** controls, plus its own +/− zoom.

---

## 6. Split view — line diagrams (Map View: Split Straight Lines)

Switching **Map View** to *Split Straight Lines* replaces the geographic schematic map with a set of
straight, per-route line diagrams — the kind of single-line station listing a transit agency publishes
for one line at a time. A control bar appears with:

- **Group by** — a dropdown of properties from your loaded data (e.g. `route`, `line`, `ref`). Each
  distinct value becomes one line in the diagram. When several route features share one group's value
  — most commonly the same line exported once per direction (inbound/outbound) — only the single most
  detailed one is kept as that group's line, so a directional duplicate never shows up as a second
  overlapping line. A feature with no value for the chosen property lands in one shared "Ungrouped"
  line rather than being dropped.
- **Orientation** — *Horizontal* (default, lines stack as rows top-to-bottom) or *Vertical* (lines
  arranged as columns left-to-right).
- **Label orientation** — Horizontal (default), Vertical, or Inclined — independent of the main map's
  own Label orientation setting.
- **Lines** — a dropdown-style filter for which routes to show: reads "All" (default), the one line's
  name when exactly one is selected, or "Multiple" when more than one but not all are selected. Click
  it to open a checklist with an "All" shortcut and one checkbox per line.

Stations are spaced evenly by count along each line (not by real-world distance — this is a ladder
diagram, not a scaled-down map), with the gap between stops and the thickness of each line both sized
off the longest label actually on screen, so text never overlaps regardless of the orientation
settings. A route with no recognizable named stops falls back to showing every digitized vertex as an
unlabeled tick.

Split view works entirely off each route's own topology (which stop comes after which) — it never
touches the main map's data or layout, so switching it on and back off leaves everything else exactly
as it was.

---

## 7. Undo, redo, and keyboard shortcuts

- **Cmd/Ctrl + Z** — undo the last style, label, shape, or layer-order edit.
- **Cmd/Ctrl + Y** (or **Cmd/Ctrl + Shift + Z**) — redo.
- **Escape** — closes whichever modal or popover is currently open.
- **Enter / Space** on the upload dropzone — opens the file picker (keyboard-accessible upload).

Undo/redo covers style, label, shape, and layer-order edits — not the initial data import itself
(there's no meaningful "undo" back to a blank canvas).

---

## 8. Tips

- **Why octilinear?** Real geography is messy — wiggly roads, uneven spacing. A schematic map (think
  subway maps) simplifies geometry, straightens lines, and snaps angles to a small set of directions
  so the result reads cleanly at a glance, at the cost of true geographic accuracy. Schemify simplifies
  each line/polygon, builds a graph of shared points, then iteratively nudges nodes so edges align to
  the snapped angles while keeping relative topology. At junctions with 3+ connections a perfect fit
  isn't always possible — the angle solver is a fast heuristic, not a full constraint solver, so busy
  junctions may land a few degrees off-grid.
- If a city fetch fails, it's usually a cross-origin network restriction — try the direct GeoJSON URL
  field, or download the feed yourself and use the upload/paste options instead.
- Everything runs in your browser: no server, no install, no build step, and your map data never
  leaves your machine except when you explicitly export a file.

---

Found something this tutorial doesn't cover, or something that's changed since? Use **Report a bug** /
**Request a feature** in the footer, or open an issue directly on
[GitHub](https://github.com/arkarjun/Schemify).
