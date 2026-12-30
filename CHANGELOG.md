# Changelog

All notable changes to this theme are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/): a change that breaks existing reports is a major
version; new presets, new tokens and visual refinements are a minor version.

## [Unreleased]

## [1.2.0] - 2026-12-30

After you import this version, tables and matrices lose their Filter and Sort buttons, and content
sits closer to the visual title. Check pages where a visual was sized to the old spacing.

- Tables and matrices no longer show the **Filter** and **Sort** action buttons by default.
  Power BI's base theme (Fluent2-CY26SU11) switches them on, which pushed the content down.
  Switch them on per visual under _General → Action buttons_. They are styled for that case:
  small outline buttons level with the title, tinted in the primary colour while selected. The
  *Tables & Matrix* page of the preview shows them.
- Less space between the title and the content: `spaceAbovePlotArea` is 0 on tables, matrices
  and the gauge, and 6 px on everything else. The same base theme adds 16 px there, on top of
  `spaceBelowTitle`. Cards and slicers need the 6 px, or the title touches the tile.
- Matrix: the row grand total is at the bottom and row subtotals are at the top, now set
  explicitly. This looks the same as Power BI's own default. The two properties need Desktop
  2.161 and a theme import version of 2.16.0.
- Schema 2.161.
- Text class `title` is 13 pt instead of 23 pt. Power BI uses it for axis titles, small
  multiple titles, slicer headers and the multi-row card title, not for page titles, so an
  axis title switched on rendered larger than the visual title above it. The `Page Header`
  textbox preset keeps 23 pt.
- Text class `largeTitle` is 16 pt instead of 19 pt, and visual titles and the
  `Section Header` shape preset read it instead of `header`. Visual titles already rendered at
  16 pt, so nothing changes on the page; the class now matches what is drawn, and the colour
  set under *Large title* in the Theme pane belongs to the same class as the title size.

## [1.1.0] - 2026-12-12

Existing reports change slightly when they re-import the theme: card corners are 12 px, the
matrix Total column is grey, and the gauge title is left-aligned.

- Seven button slicer presets: `Segmented`, `Dark Switch`, `Stepper`, `Mini Tiles`,
  `Folder Tabs`, `Value Chips` and `Accent Tiles`. Three of them show
  a measure from the **Highlight label** well as a second line.
- Two card presets with a trend chart type: `KPI Trend Area` (smooth line with area fill) and
  `KPI Trend Columns`.
- Card preset `KPI Tile Icon`: `KPI Tile` with a 40 px icon slot on the right. The icon is an
  image URL set on the visual.
- Shape preset `Section Header`: a title and subtitle above a visual whose container padding is
  0, such as a treemap or a map, where the container title sits on the edge.
- Cards: every card preset and the default card use `borders.corners` (12 px) for their tile.
  `KPI Tile`, `KPI Card`, `KPI Card 2` and the default card had 6 px.
- `Info Panel` and `Record View` draw square inner tiles. With the 12 px tile radius their
  rounded corners cut off the first letter of the bottom value.
- `KPI Tile Icon` has equal top and bottom margins (20 px), so the label, value and icon sit
  centred in the card.
- Matrix: the Total column has the same grey as the Total row. The cell where they meet
  follows the column, so this is the only way to keep the Total row grey to its last cell.
- Button preset `Icon`: when pressed it turns light grey with a primary icon, like
  `Back Button`. It used to turn solid primary and hide its icon.
- New token `dataColors.primary_tint` (light `#E7F2F1`, dark `#14332F`) for tinted selected
  states.
- `Dark KPI Card`: no top accent bar and no divider any more, 24 px padding like `KPI Tile`,
  and its trend is a smooth line with a faint area fill in the accent colour.
- Hover tooltips use the new token `font.chrome.tooltip` (10 pt, was 11). Tooltips do not
  scale with the canvas, so on a fitted page they looked too large.
- Gauge: the filled arc is the primary colour instead of its lighter tint, and the target line
  and label are neutral (text and muted text) instead of the secondary purple.
- Classic slicers (list, dropdown, hierarchy): checked boxes are the primary colour instead of
  black, through `slicer.selectionIcon.color`.
- KPI visual: the trend area is a faint tint of the status colour instead of a solid red or
  green block. `kpi.trendline.transparency` works backwards (it is the opacity), so the theme
  sets 15.
- Preview report: the Cards page shows every card preset, including `KPI Tile` and
  `KPI Trend Columns`, at the height the content needs, and the `Info Panel` carries icons
  (Fluent UI System Icons, MIT).
- Preview report: the Filtering page is laid out on a grid with 88 px tile slicers, the Cards
  page shows two cards with a trend instead of an empty `Dark Panel`, and the page texts are
  rewritten.
- Preview report: the Product mix and Sales pipeline pages are rebuilt. Product mix has cards
  with a trend, a subcategory table and margin against last year by month; Sales pipeline has
  icon cards, a stage table and a text box that explains the funnel.
- Preview report: euro values show in thousands (set per visual; a theme-wide display unit
  also turns percentages into "0,1K%"). Visual titles name what the chart shows, matrices and
  tables fit without scrolling, and the scatter chart is back on the default style because
  `Minimal` hides the axis it needs.
- Preview report, Tables & Matrix: the large table is on the theme default, and the Embedded
  matrix sits in a rectangle next to a bar chart, the way the preset is meant to be used.
- Preview report: the Gantt cards carry icons, and the Treemap and Maps pages put their titles
  in a `Section Header` above the visual.
- Preview report: page **Style presets** with one visual per new preset, named after it.
- Card trend charts (Desktop 2.160, preview): a card with a field in **Trend axis** gets a
  2 px straight line in the first palette colour, no markers, axes off, muted axis and data
  labels when switched on, hairline gridlines, and padding that lines the chart up with the
  card's label and value. `KPI Tile` uses its 24 px margins; `Dark KPI Card` draws the trend
  in its accent colour.
- The divider between a card's value and its trend or reference labels takes
  `borders.color`. In the dark variant it was near-white.
- Schema 2.160.
- Documented: Desktop ignores theme objects that are newer than the report's
  `reportVersionAtImport.visual`. Re-import the theme in Desktop 2.160 before expecting the
  trend styling in an existing report.

- Documentation site on GitHub Pages: overview, palette with live contrast values, gallery, FAQ,
  and the reference, changelog and agent guide rendered from the Markdown in the repository.
- CI runs on Node 24 with `actions/checkout` and `actions/setup-node` v7.
- Gauge: the title is left-aligned like every other visual title. It used to be centred.
- Releases attach `Sightline-Preview.pbix`, the preview report with its data.
- README: shorter, with more screenshots. The "Why not …?" answers moved to `docs/faq.md`.

## [1.0.0]

First public release.

- Light and dark theme for Power BI report theme schema 2.159, covering 45 visual types,
  the filter pane and the page.
- Design language after shadcn/ui: zinc neutrals, petrol as the single brand colour,
  12 px cards and 8 px controls, hairline borders, solid light gridlines.
- Chart presets `Minimal`, `Labelled`, `Dense`, `Presentation`, `Comparison` on every chart,
  plus `Markers`, `Smooth`, `Step`, `Sparkline` for lines.
- Theme versions of all Power BI built-in table and matrix styles, plus `Bordered`.
- Tile slicer drawn as segmented tabs by default; `Filled` keeps separate filled tiles.
- Build with two gates: Microsoft's JSON schema and a design linter (WCAG contrast,
  palette, surfaces, type scale). A theme that fails either never reaches `dist/`.
- Every visual container takes the card surface from the theme, so the dark variant has no white
  chart panels left over from Power BI's base theme.
- Preview report (`pbi/Preview.pbip`) showing every visual type on fictional data.

[Unreleased]: https://github.com/itschrishaas/sightline-powerbi-theme/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/itschrishaas/sightline-powerbi-theme/releases/tag/v1.2.0
[1.1.0]: https://github.com/itschrishaas/sightline-powerbi-theme/releases/tag/v1.1.0
[1.0.0]: https://github.com/itschrishaas/sightline-powerbi-theme/releases/tag/v1.0.0
