# Sightline reference

How the theme is built and why it looks the way it does. For a quick start, see the [README](../README.md); for working on the theme with a coding agent, see [CLAUDE.md](../CLAUDE.md).

## Commands

| Command               | Effect                                                                                                  |
| --------------------- | ------------------------------------------------------------------------------------------------------- |
| `npm run build`       | build light + dark, run both gates                                                                      |
| `npm run build:light` | `dist/theme.json` only                                                                                  |
| `npm run build:dark`  | `dist/theme.dark.json` only                                                                             |
| `npm run validate`    | JSON schema check of both built themes                                                                  |
| `npm run lint`        | design gate on both variants (contrast, palette, type steps, surfaces)                                  |
| `npm run site`        | build the documentation site into `_site/` (published to GitHub Pages by `.github/workflows/pages.yml`) |
| `npm run format`      | Prettier across `src/**/*.json` and `scripts/**/*.js` (`format:check` in CI)                            |

## Design language

The look borrows from [shadcn/ui](https://ui.shadcn.com) (MIT): quiet neutral surfaces, one brand colour, and hierarchy from type weight and muted text instead of boxes and colour.

| shadcn/ui                                           | In this theme                                                                                                                                                                                                                                                                                                                                                                                                                          |
| --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `background` / `card` / `border` (zinc)             | canvas `#FAFAFA`, cards `#FFFFFF`, hairline `#E7E7EA` (dark: `#09090B` / `#18181B` / `#27272A`)                                                                                                                                                                                                                                                                                                                                        |
| `foreground` / `muted-foreground`                   | text `#09090B`, muted `#6B6B73`: a touch darker than zinc-500, so it still clears 4.5:1 on the muted track                                                                                                                                                                                                                                                                                                                             |
| `rounded-xl` cards, `rounded-md` controls           | `borders.corners` 12 px for visuals, `borders.controlCorners` 8 px for buttons, slicers and navigators                                                                                                                                                                                                                                                                                                                                 |
| `CardTitle` + `CardDescription`                     | visual titles 16 pt Semibold, subtitles 11 pt muted                                                                                                                                                                                                                                                                                                                                                                                    |
| Charts: `CartesianGrid`, muted ticks                | solid gridlines in the border colour, axis labels in muted text                                                                                                                                                                                                                                                                                                                                                                        |
| `Tabs`                                              | the tile slicer's default style: a muted track with the selected tab raised in white and outlined                                                                                                                                                                                                                                                                                                                                      |
| `Button` variants                                   | `default` = outline, `selected` = primary fill, `secondary` = primary outline                                                                                                                                                                                                                                                                                                                                                          |
| `Table` (`TableHead` / `TableCell` / `TableFooter`) | table and matrix share one anatomy: muted semibold headers over a hairline, regular cells with row hairlines only (no zebra, no vertical rules), and the total row as a light `#FAFAFA` footer band in Semibold rather than Bold. The matrix Total column has the same grey as the total row, so the cell where they meet stays grey. `Bordered` (table and matrix) adds vertical hairlines in the same colour, for wide numeric grids |
| Stat card (`section-cards`)                         | the default card puts the muted label above a semibold value                                                                                                                                                                                                                                                                                                                                                                           |

Two shadcn habits are left out on purpose. There is no drop shadow, because Power BI renders shadows coarsely; the design gate (`surface/elevation`) fails a global one. And bars stay square, because Power BI has no bar corner radius.

## Two gates, two questions

The build aborts if either gate fails.

**`scripts/validate.js`** answers: _is this valid Power BI?_ It checks the built theme against the JSON schema in `dist/schema.json`.

**`scripts/lint-design.js`** answers: _is this valid design?_ Its checks turn the design rules into build errors:

| Rule                  | Checks                                                                                                    |
| --------------------- | --------------------------------------------------------------------------------------------------------- |
| `contrast/text`       | every text token ≥ 4.5:1 on its declared surface (WCAG 1.4.3 AA)                                          |
| `contrast/palette`    | every palette slot ≥ 3:1 on canvas **and** card (WCAG 1.4.11)                                             |
| `contrast/semantic`   | semantic fill colours ≥ 3:1                                                                               |
| `contrast/affordance` | interactive borders ≥ 3:1, so the edge of a control stays visible                                         |
| `contrast/onFill`     | label on a filled selected state ≥ 4.5:1 (light: white on dark, dark: dark on light)                      |
| `palette/unique`      | no duplicate hex, so no two series share a colour                                                         |
| `palette/length`      | 8 slots maximum                                                                                           |
| `palette/brand`       | white text on the primary colour must clear the floor, or a filled control needs a darker shade           |
| `palette/semantic`    | good/warning/bad colours not spent as an arbitrary category                                               |
| `ramp/sequential`     | sequential ramp strictly monotonic, direction matching the variant                                        |
| `type/step`           | adjacent font steps ≥ 1.15× apart                                                                         |
| `type/collapse`       | `title` ≠ `largeTitle`, `label` ≠ `smallLabel`                                                            |
| `type/callout`        | KPI headline value ≥ 24 pt                                                                                |
| `surface/separation`  | at least one of canvas step ≥ 1.08:1, a visible card edge, or elevation separates a visual from the page  |
| `surface/hairline`    | the card edge stays between 1.1:1 and 1.25:1; below that it is invisible, above it reads as a box outline |
| `surface/elevation`   | `dropShadow` not enabled globally, because Power BI renders it coarsely at every strength                 |
| `surface/page`        | page background not set to `transparency: 100`                                                            |
| `surface/shadow`      | no visual carrying both `shadow` **and** `dropShadow`                                                     |
| `build/palette`       | `dist.dataColors` === `chartPalette`                                                                      |

Thresholds are collected in the `FLOOR` object at the top of `scripts/lint-design.js`.

One rule is wired up but currently inert: `contrast/affordance` iterates `a11y.interactiveBorderTokens`, which is empty because no border in this theme carries state on its own. It starts reporting the moment a token is listed there.

`contrast/palette` normally holds every slot to 3:1. If you fork the theme for a brand whose mandated colour is itself below 3:1, name it in `a11y.markFloorToken`: the floor then drops to that colour's own contrast and the gate says so. No such token is declared here, so the floor is the full 3:1.

Findings can be waived per rule via the `a11y.waivers` map in `src/variables.json` (and `src/themes/dark.json`). A waived finding is reported as _decided, not blocking_, with its reason printed next to it. Both variants currently pass with no waivers.

## Project structure

```
src/
├── variables.json          # design tokens (light) + a11y contract
├── themes/dark.json        # token overrides for the dark variant
├── theme.json              # theme root: name, colour roles, schema version
├── text.json               # textClasses
├── definitions/            # shared fragments, referenced as {{def.<folder>.<key>}}
│   ├── chart/              # categoryAxis · valueAxis · labels · legend · totals
│   ├── table/              # columnHeaders · values · grid · total
│   └── preset/             # the chart style presets
└── visuals/                # global.json (wildcards), page.json, one file per visual type
dist/
├── theme.json              # light → "Sightline"
├── theme.dark.json         # dark  → "Sightline Dark"
└── schema.json             # downloaded on build, git-ignored
scripts/
├── lib/tokens.js           # token loading and the strict template resolver
├── build.js                # compile, gate, then write dist/ (--variant <name>)
├── validate.js             # gate 1: JSON schema
├── lint-design.js          # gate 2: design rules
└── fetch-schema.js         # downloads the schema named in src/theme.json
pbi/Preview.pbip            # preview report: every visual type on the theme
docs/                       # this reference, FAQ, screenshots, cover art, parked experiments
.github/workflows/build.yml # CI: format check, build with both gates, dist/ up to date
```

## Token architecture

Every token lives at the top level of `src/variables.json`, in these groups:

| Group          | Contents                                                                  | Notes                                                                                                                                                    |
| -------------- | ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `surfaces`     | `canvas` · `card` · `sunken`                                              | `canvas` `#FAFAFA`, `card` `#ffffff`, `sunken` `#F4F4F5` (dark: `#09090B` / `#18181B` / `#09090B`)                                                       |
| `chartPalette` | **ordered array**, 8 slots, all distinct                                  | becomes `dataColors` in the built theme 1:1; slot N → series N                                                                                           |
| `dataColors`   | named colour aliases                                                      | `primary`, `secondary`, hue names (`red`, `blue`, …) and the directional trio `positive` / `neutral` / `negative`; the templates reference these by name |
| `otherColors`  | neutrals and text                                                         | `text`, `text_muted`, `white`, `black`, four greys, `light` / `dark` / `light_active`                                                                    |
| `semantic`     | `positive_fill` · `warning_fill` · `negative_fill` · `neutral_fill`       | status colours, checked by the gate and kept out of the series palette                                                                                   |
| `sequential`   | `step1` … `step6`                                                         | single-hue ramp for magnitude, darkening as values rise (lightening in dark)                                                                             |
| `borders`      | `corners` (12) · `controlCorners` (8) · `width` (1) · `color` (`#E7E7EA`) | one edge colour for card edges, dividers and gridlines; `controlCorners` rounds buttons, slicers and navigators                                          |
| `font`         | `sizes` · `chrome` · `family` · `semibold` · `bold`                       | two size scales, see below                                                                                                                               |
| `gridlines`    | the full gridline property set                                            | applied identically to both axes                                                                                                                         |
| `buttons`      | `default` · `hover` · `pressed` · `selected` · `secondary`                | each a complete `value` / `background` / `border` triple                                                                                                 |
| `margin`       | `10`                                                                      | a bare number                                                                                                                                            |
| `a11y`         | check contract                                                            | tells the gate which token lands on which surface, plus `waivers`                                                                                        |

`dataColors.positive` / `neutral` / `negative` map onto green `#2B8A3E`, slate `#5F6B7A` and red `#C92A2A`. Green and red are left out of the series palette, so a reader does not have to wonder whether a red bar means "bad" or "category 5".

### The series palette

8 slots per variant. Contrast is measured against the canvas, the harsher of the two surfaces.

| Slot | Light     | Contrast on `#FAFAFA` | Dark      | Contrast on `#09090B` | Hue                |
| ---- | --------- | --------------------- | --------- | --------------------- | ------------------ |
| 1    | `#0F766E` | 5.24                  | `#2DD4BF` | 10.69                 | petrol (primary)   |
| 2    | `#D9480F` | 4.12                  | `#FF8A50` | 8.53                  | orange             |
| 3    | `#7B4FD6` | 5.12                  | `#B39BFF` | 8.57                  | violet             |
| 4    | `#C2255C` | 5.42                  | `#F06A9B` | 6.86                  | magenta            |
| 5    | `#9A6B00` | 4.49                  | `#E0B341` | 10.13                 | ochre              |
| 6    | `#5C7F1E` | 4.46                  | `#9CC35A` | 9.82                  | olive              |
| 7    | `#2F7CB8` | 4.28                  | `#5EB1F2` | 8.57                  | sky                |
| 8    | `#5F6B7A` | 5.20                  | `#9BA6B5` | 8.07                  | slate, for "Other" |

Slot N names the same hue in both variants, so a report keeps its colour meaning when switched to dark.

The order alternates cool and warm hues (petrol, orange, violet, magenta, …) so that the first few series, which is what most charts have, stay apart for readers with red-green colour-vision deficiency. From five series on, add a second channel such as direct labels or distinct markers; no palette keeps eight hues apart on colour alone.

Status colours (`semantic`): positive `#2B8A3E` / `#55C26F`, warning `#B35C00` / `#FFA94D`, negative `#C92A2A` / `#FF7676` (light / dark).

### Font sizes

Two separate scales, because they scale differently.

**`font.sizes`** is for the canvas. The 1920×1080 canvas is scaled down to the window width in the browser (typically ~0.78×), so canvas text appears smaller than its point size. That is why the floor is 11 pt, not 9.

| Step   | pt  | Role                                      |
| ------ | --- | ----------------------------------------- |
| `xs`   | 11  | axes, legend, data labels, subtitles      |
| `s`    | 13  | body text, table values, slicers, buttons, axis and slicer titles (`title`) |
| `m`    | 16  | visual titles (`largeTitle`), card labels, emphasis, `header` |
| `l`    | 19  | `Dark Panel` title, button icons          |
| `xl`   | 23  | page titles (`Page Header` textbox)       |
| `xxl`  | 28  | KPI headline value (`callout`)            |
| `xxxl` | 36  | hero KPI                                  |

Neighbouring steps are 1.18 to 1.29 times apart, enough to read as a change in level.

**`font.chrome`** is for the filter pane, which sits outside the canvas and does not scale with it. It needs smaller numbers than the canvas scale: `title` 12, `header` 11, `body` 11. `tooltip` (10) is the hover tooltip (`visualTooltip`): Power BI draws it in screen pixels, so it does not shrink when the canvas is fitted to a smaller window, and at 11 it read about 1.3 times larger than the 13 pt card labels next to it.

### Weights

Distinguish by weight first, by size second.

| Element                                 | Weight                 |
| --------------------------------------- | ---------------------- |
| page and visual titles                  | Semibold               |
| table column headers, card labels       | Semibold               |
| axes, data labels, legend, table values | Regular                |
| KPI headline value                      | Bold, and nowhere else |

### Gridlines

One `gridlines` group in `src/variables.json`, applied identically by both `def.chart.categoryAxis` and `def.chart.valueAxis`:

| Property               | Value                                        |
| ---------------------- | -------------------------------------------- |
| `gridlineShow`         | `true`, on both axes                         |
| `gridlineStyle`        | `solid`, a hairline like shadcn's chart grid |
| `gridlineColor`        | `borders.color`                              |
| `gridlineThickness`    | `1`                                          |
| `gridlineTransparency` | `0`                                          |
| `gridlineDashCap`      | `square`                                     |

Because both axes read the same group, a bar chart gets a grid across its category axis too. Turning that off means splitting the group, or overriding `gridlineShow` in `categoryAxis.json`. See _Known limitations_.

### Data labels

`def.chart.labels` sets `show: false`; report authors switch them on where they help, and the labels themselves carry no `labelPrecision`, so they inherit the measure's number format instead of rendering whole numbers as `1234.0`. It is still set in three other places: `def.chart.totals` (`1`), `filledMap` (`1`) and `pivotTable` (`0`).

`scripts/build.js` adds label precision for some visual types after the visual files are merged (`LABEL_PRECISION`). Without it, percentages render with Power BI's automatic two decimals (`15,47%`, `€ 3M (19,84%)`), and the funnel's automatic millions turn small stages into `€ 0M`. The build sets `percentageLabelPrecision: 0` on `pieChart`, `donutChart` and `funnel`, `labelPrecision: 1` on `funnel`, and `labelPrecision: 0` on the two `hundredPercentStacked*` bar/column types, in every style. These settings cannot live in the shared preset label objects: `percentageLabelPrecision` exists only on those three visuals, and `labelPrecision: 0` on an ordinary bar chart would turn `€ 1,3M` into `€ 1M`.

### Button states

Light variant, from the `buttons` group. `value.fontFamily` is Segoe UI Semibold at `font.sizes.s` in every state.

| State      | Background                     | Text               | Border                     |
| ---------- | ------------------------------ | ------------------ | -------------------------- |
| `default`  | `otherColors.white`            | `otherColors.text` | `#E7E7EA`, 1 px            |
| `hover`    | `#F4F4F5`                      | `otherColors.text` | `#E7E7EA`, 1 px            |
| `pressed`  | `#E4E4E7`                      | `otherColors.text` | `#D4D4D8`, 1 px            |
| `selected` | `dataColors.primary` `#0F766E` | white, 5.47:1      | `dataColors.primary`, 1 px |

A `buttons.secondary` set mirrors these four with a transparent ground and the primary colour as text and border.

The dark variant inverts the selected state: `#09090B` on `#2DD4BF` is 10.69:1. White on the same petrol would be 1.86:1, which is what a dark variant derived automatically from the light one gets wrong.

There is no `focus` state: Power BI does not expose focus-ring styling as a theme property, so the Power BI default applies. Do not override it.

## Template syntax

Templates are plain JSON. A string that is exactly `"{{path.to.token}}"` is replaced by that token's value, keeping its JSON type: a number stays a number, a colour object stays an object.

```json
"fontSize": "{{font.sizes.m}}"
"color": "{{otherColors.text}}"
"categoryAxis": "{{def.chart.categoryAxis}}"
```

The same rule covers all namespaces:

| Namespace                                    | Source                                                                      |
| -------------------------------------------- | --------------------------------------------------------------------------- |
| tokens (`otherColors`, `font`, `borders`, …) | `src/variables.json`, plus `src/themes/<variant>.json` for a variant        |
| `text.<class>.<prop>`                        | `src/text.json`, the theme's `textClasses`                                  |
| `def.<folder>.<key>`                         | `src/definitions/<folder>/*.json`, each file contributes its top-level keys |

Tokens may reference other tokens, and definitions may reference tokens and other definitions. There is no other syntax: no blocks, no helpers, no interpolation inside a longer string.

The resolver (`scripts/lib/tokens.js`) is strict. The build stops with the file and JSON path for an unknown token, a reference cycle, a token embedded in a longer string, invalid JSON, and two files defining the same definition key or the same visual type.

## Wildcards: what lives where

Power BI reads `visualStyles` at three levels, and each one can be `"*"`:

```
visualStyles.<visual>.<style>.<object>
```

| Level                 | In this theme               | Holds                                                                                                                       |
| --------------------- | --------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `["*"]["*"]["*"]`     | `src/visuals/global.json`   | the base `fontFamily` for every object of every visual                                                                      |
| `["*"]["*"].<object>` | `src/visuals/global.json`   | container chrome (background, title, border, padding, header, tooltip) and the shared `categoryAxis`, `valueAxis`, `legend` |
| `[<visual>]["*"]`     | `src/visuals/<visual>.json` | what differs for that visual                                                                                                |
| `[<visual>][<name>]`  | same file                   | named presets, chosen per visual in the format pane                                                                         |

The more specific level wins, property by property. A visual file therefore only states what differs from the shared defaults. For example, `funnel` and `waterfallChart` override `categoryAxis` with their own variants.

Not everything belongs at the top. `labels` stays per visual: its shared default is `show: false`, and as a wildcard it would also switch off the labels on treemaps, maps and gauges. A font family set only by the wildcard also reaches objects the theme never styled. The donut's centre value turned regular that way, so `donutChart.value` sets its family explicitly.

When moving anything up a level, compare screenshots of every preview page before and after. The move into the wildcards was checked this way: every page was pixel-identical apart from map tiles, which load asynchronously.

## Common tasks

### Change a colour

In `src/variables.json` only. If the design gate aborts, the new colour is below a contrast threshold; the message names the actual and the required value.

### Add a new data colour to the series palette

Extend `chartPalette` in `src/variables.json` and `src/themes/dark.json`. The gate checks uniqueness, length and contrast on both surfaces.

### Add a new visual

```json
{
  "$schema": "https://raw.githubusercontent.com/microsoft/powerbi-desktop-samples/refs/heads/main/Report%20Theme%20JSON%20Schema/reportThemeSchema-2.161.json",
  "name": "<visualType>",
  "visualStyles": {
    "<visualType>": {
      "*": {
        "labels": "{{def.chart.labels}}"
      }
    }
  }
}
```

Then `npm run build`. Axes, legend, base font and container chrome already come from the wildcards in `global.json`. Add only what differs, and pull in partials wherever they fit.

### Add a new visual style

Add a key next to `"*"` in the corresponding visual file; the name has to be assigned as the style name in the report.

Existing custom styles (as opposed to the chart presets below): `cardVisual` → `KPI Tile`, `KPI Tile Icon`, `KPI Trend Area`, `KPI Trend Columns`, `KPI Card`, `KPI Card 2`, `Record View`, `Info Panel`, `Dark KPI Card` · `tableEx` → `Bordered`, `Condensed` · `pivotTable` → `Record View`, `Condensed`, `Embedded`, `Bordered` · `advancedSlicerVisual` → `Filled`, `Text Slicer`, `Tab`, `Badge`, `Segmented`, `Dark Switch`, `Stepper`, `Mini Tiles`, `Folder Tabs`, `Value Chips`, `Accent Tiles` · `actionButton` → `Navigator`, `Back Button`, `Icon` · `shape` → `Page Header`, `Section Header`, `Dark Panel` · `textbox` → `Page Header`.

**Embedded** (matrix) switches off the matrix's own background, border and padding. Use it for a matrix that shares a container with another visual: put a `shape` with the theme default behind both, give the shape the title, and switch the matrix title off.

**Section Header** is a heading above a visual whose container padding is 0 (treemap, decomposition tree, key influencers, Azure Map). On those the container title sits on the edge of the card, so switch it off and put a 48 px `shape` with this preset above the visual instead. It uses the visual title and subtitle styles, has no fill and no border, and the visual starts 8 px below it.

The tile slicer's `"*"` style is a segmented control in the shape of shadcn's Tabs. It sets `layout.style: "Table"`, because the track (`layout.backgroundShow`) renders only in that style. It has no fixed tile height, so it fits a 88 px header row under its own title. `Filled` keeps the earlier look: separate 40 px tiles, with the selected one filled in the primary colour.

**Button slicer presets.** Seven more looks for the tile slicer, all built from existing tokens
plus `dataColors.primary_tint`. Each one sets its own `layout`, `value`, `fillCustom` and
`outline`, so nothing of the `"*"` track leaks into it.

| Preset         | Look                                                                                   | Selection | For                            |
| -------------- | -------------------------------------------------------------------------------------- | --------- | ------------------------------ |
| `Segmented`    | muted track, the selected segment is a card-coloured tile with a soft shadow           | single    | period switches (7D, 30D, YTD) |
| `Dark Switch`  | rounded `darkPanel` track, the selected item is a light pill inset by 4 px             | single    | currency, unit, mode           |
| `Stepper`      | chevrons (`arrowChevron`) in the tint, the selected stage filled in the primary colour | single    | pipeline stages, process steps |
| `Mini Tiles`   | small tiles, the selected ones tinted with a primary outline                           | multi     | months, weekdays               |
| `Folder Tabs`  | rounded top corners on a shared primary baseline, active tab filled                    | single    | sections of a page             |
| `Value Chips`  | value with a second line underneath, the selected chips filled in the primary colour   | multi     | regions with their sales       |
| `Accent Tiles` | hairline tiles, the selected one tinted with a 4 px left accent bar and a second line  | multi     | categories with their share    |

The second line in `Stepper`, `Value Chips` and `Accent Tiles` comes from the **Highlight
label** well (PBIR role `Label`): put a measure there. Tile size comes from the preset.
`layout.rowCount` and `columnCount` from a theme are ignored (Desktop 2.160.1233), but
`autoGrid` (_Fit to space_) together with `showFixedSize` and `fixedWidth` works, and
`customizePadding` must be on for the width to apply. So every preset except `Segmented` and
`Dark Switch` (which fill their track) fixes its tile width and aligns left: month tiles stay
small however wide the visual is. `fixedHeight` is ignored: in a single row the tiles take the
height of the visual, with _Fit to space_ on or off. That is why there is no round-button
preset (an `oval` tile turns into an upright ellipse) and no check-mark preset (from the theme
`selectionIcon` draws a small radio dot, not a check). Size the visual's height to the tiles. `selection.strictSingleSelect` from the theme also works;
the single-select presets use it.

**Power BI built-in table and matrix styles.** The style picker offers Power BI built-ins such as _Alternating rows_ or _Bold header_. Their internal names are written without spaces. A theme style under such a name replaces the built-in look. Without one, the built-ins render exactly like `"*"`, because the theme values win. `ContrastAlternatingRows` also broke: its white band text landed on the theme white band, so every second row disappeared. The theme therefore defines each built-in for `tableEx` and `pivotTable`, in theme colours:

| Built-in (internal name)  | Look in this theme                                                           |
| ------------------------- | ---------------------------------------------------------------------------- |
| `Minimal`                 | header hairline only, no row rules                                           |
| `BoldHeader`              | muted header band (`#F4F4F5`), header text in the foreground colour          |
| `AlternatingRows`         | zebra in `otherColors.light`                                                 |
| `ContrastAlternatingRows` | zebra in `otherColors.gray_lighter`, text stays readable                     |
| `FlashyRows`              | zebra in the brand tint `sequential.step1`                                   |
| `BoldHeaderFlashyRows`    | brand-tint zebra under a primary header with the selected-button text colour |
| `Sparse`                  | row padding 14                                                               |
| `Condensed`               | row padding 5                                                                |

`Default` and `None` are left alone. `Default` already is `"*"`, and `None` stays the escape hatch for conditional cell colours.

`Tab` is the name of one of Power BI's own button-slicer presets. Without a theme style of that name, a slicer set to it inherited the `"*"` selected state: white text on a transparent fill, so the selected tab disappeared. The theme's `Tab` is a copy of `Text Slicer` without its forced single select: primary-coloured text plus an underline on the selected item.

`ganttChart` (the native Gantt, preview since Desktop 2.159) has a `"*"` style built only from existing tokens: the primary colour cascading from `row.color`, `borders.color` row dividers, the shared gridline tokens on the time axis, and table typography for the column panel. Bars sit at `transparency: 65`, and progress is drawn in the full colour on top (`progress.customizeColor`, `relativeHeight: 100`). Done work therefore reads as solid and open work as pale. Power BI's default does the opposite: a white overlay makes finished tasks look faded. None of the Gantt objects take `$id`. Its columns must be measures (`SELECTEDVALUE` behind `ISINSCOPE`): a text column in the Columns well becomes an extra grouping level and replaces the task label.

### `KPI Tile`: a web-style stat card

The style for KPI rows. It derives from `KPI Card` and changes only what made that card look cramped: a muted 13 px label above a 28 px Semibold value, no accent bar, no divider, comparison lines in 11 px (muted title, value in text colour, delta muted), and more space around the content.

The space comes from `padding[$id=default]` with `leftMargin` / `rightMargin` / `topMargin` / `bottomMargin` (24 / 24 / 24 / 16). The `top` / `left` / … keys in the same entry do not move the content (checked on the render). Neither do the container padding VCO or `layout.paddingUniform`, which shrink or shift the whole tile, nor `cardCalloutArea` padding, which clips the label and value inside a fixed-height area. Empty deltas use `showBlankAs: " "`: an empty string renders as "(Blank)".

Data-driven colour (red when behind target) belongs on the visual as a conditional `value.fontColor` or `referenceLabelValue.valueFontColor`; the theme cannot know the sign.

### The inverted pair: `Dark KPI Card` and `Dark Panel`

Two opt-in styles that put an inverted, dark plane on the page: a hero KPI band
at the top of a report, a dark section behind a group of visuals, a cover strip. They share
the surface, border and accent, so a `shape` set to `Dark Panel` can
sit directly behind or beside `cardVisual` tiles set to `Dark KPI Card` without a seam.

|         | `cardVisual` → `Dark KPI Card`                            | `shape` → `Dark Panel`                                                            |
| ------- | --------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Surface | `darkPanel.surface`, corner radius from `borders.corners` | same                                                                              |
| Edge    | no outline; the fill is the edge                          | 1 px `darkPanel.border` outline                                                   |
| Accent  | inner top-left glow, no accent bar, no divider            | none; the shape visual's glow is outer-only and reads as a halo on a light canvas |
| Type    | label `s` muted / value `xxl` bold white                  | text `m` semibold white, title `xl` bold                                          |
| Padding | 24 px sides and top, 16 px bottom, like `KPI Tile`        | 16 / 12 px text margins                                                           |

**`$id` is per object, not per visual.** On `cardVisual` the style entries need
`"$id": "default"` or they no-op. On `shape` it splits: `fill`, `shadow` and `outline`
need it (without `$id` on `outline`, `lineColor` is dropped and Desktop draws its own
default stroke), while the `shape` object must not have it, or the corner
radius and `tileShape` are silently dropped and the rectangle comes back square. The
`"*"` block in `src/visuals/shape.json` already encodes the split; follow it
object by object. This was checked on the render with a pixel check; the schema does not say so.

**Chrome colours belong to the page.** Both styles' container `title`
and `subTitle` draw _above_ the visual, on the page surface, so they use
`otherColors.text` / `text_muted`, not the light `darkPanel` tokens. Only the card's own
label/value and the shape's `text` object sit on the dark fill. Related: a card preset
that hides the title hides the subtitle with it, so a label on a `Dark KPI Card` has to
go in the title slot.

Both draw from a dedicated `darkPanel` token block in `src/variables.json`, not from
`surfaces`, `borders` or `dataColors`, so the default `"*"` look stays as it is. The dark
variant overrides `darkPanel` in `src/themes/dark.json`: on a dark canvas the panel cannot
go darker than the page, so it becomes a _raised_ slightly teal plane (`#1A2624`) instead of
a sunken near-black one.

Like a chart preset, both are picked per visual under
**Format visual → Style preset**.

### Card trend charts (sparklines)

Since the November 2026 release (Desktop 2.160, theme schema 2.160) a card draws a small
chart under its value once a field sits in **Trend axis (Preview)**. In PBIR that well is the
query role `TrendVisualCategory`. It is a real chart, so the theme styles
it like every other chart. The look comes from `"*"` and carries into every card preset:

| Object                  | What the theme sets                                                                                                                                                                                        |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `lineTrendVisual`       | 2 px solid, `linear`, no markers, no area fill, the same line as `lineChart` `"*"`. Markers, when switched on, are 5 px circles in the line colour; area fill, when switched on, sits at 85 % transparency |
| `barColumnTrendVisual`  | no column border, labels `OutsideEnd`                                                                                                                                                                      |
| `cartesianTrendVisual`  | both axes off (sparkline). When switched on, axis labels and data labels are `xs` in `text_muted`, like every other chart                                                                                  |
| `valueAxis`             | hairline gridlines in `gridlines.*`                                                                                                                                                                        |
| `trendVisualLibrary`    | tooltip on, legend off (`xs`, `text_muted`, top when switched on), padding                                                                                                                                 |
| `shapeMapTrendVisual`   | `sequential.step1` → `step5`, card-coloured borders                                                                                                                                                        |
| `divider` (colour only) | `borders.color`. Power BI draws a divider between value and trend on the default card; without this it is near-white in the dark variant                                                                   |

The series colour is not set: the first trend series takes `dataColors[0]`, further custom
values take the next palette slots. Only `Dark KPI Card` overrides it, with
`darkPanel.accent`, and gives axes, labels and gridlines its `darkPanel` colours.

**Padding aligns the trend with the text.** `trendVisualLibrary` padding is measured from the
card edge in canvas pixels; Power BI's default is about 12. The theme sets the sides to the
card's own content margin, so the line starts under the label and value: `{{margin}}` on
`"*"` (and every preset that inherits it), 24 / 24 / 8 / 16 on `KPI Tile`. Checked by pixel
measurement on Desktop 2.160.1233.

**Height.** `KPI Tile` needs 200 px for a trend: at 112 px the value is clipped, at 152 px the
chart is a flat strip. `Record View` is a list of labels and values and has no room for a trend at any
height; use another preset for cards with a trend axis.

**The y-axis starts at zero.** A measure that moves between 1.0 M and 1.5 M therefore draws a
shallow line. A theme cannot fix that, because a useful minimum depends on the data: set
**Trend chart → Value axis → Minimum** on the visual where the shape matters more than the
baseline.

**Trend presets.** `trendVisualLibrary.chartType` is themeable (`line`, `column`, `bar`,
`map`), so a preset can pick the chart. `KPI Trend Area` is `KPI Tile` with a smooth line and
an area fill at 80 % transparency; `KPI Trend Columns` is `KPI Tile` with a column trend. Both
need the same 200 px as `KPI Tile`.

**Icon preset.** `KPI Tile Icon` is `KPI Tile` with a 40 px image slot on the right, level with
the label. The icon itself is an image URL set on the visual per value (see _Card icons go into
the image slot_ under _Known pitfalls_); without one the card looks like `KPI Tile`. It needs
the same 112 px as `KPI Tile` without comparison lines.

The chart beside the value is not reachable yet. Schema 2.160 offers
`layout.collage: "ChartRight"` (and `ChartLeft`, `ChartTopRight` and others), but on Desktop
2.160.1233 it changed nothing, neither from the theme (with or without `$id`) nor set on the
visual, on cards without reference labels. CLI 0.5.0 knows only `None`, `Default` and
`Reverse` for it. Re-test with reference labels and on the next Desktop release.

**Theme objects only apply above import version 2.15.0.** Desktop applies a theme's
`visualStyles` only for objects that existed in the visual schema recorded at import time,
`report.json` → `themeCollection.customTheme.reportVersionAtImport.visual`. The trend objects
arrived with visual schema 2.15.0. A report whose theme was imported earlier (2.12.0 in the
preview report until 2026-12) ignores all of them, in `"*"` and in named presets, with or
without `$id`, while every older object in the same preset still renders. Re-importing the
theme in Desktop 2.160 records 2.15.0; when importing by script, set that value too (see
_Known pitfalls_). The same filter may explain the [parked slicer objects](parked-slicer-objects.md).

The trend objects carry no `$id`. They render with or without `"$id": "default"`; the theme
follows the form Desktop's own **Save as style preset** writes, which has none.

## Chart style presets

Every chart type ships named presets. They appear in Power BI Desktop under
**Format visual → Style preset** and leave the default look alone:
`"*"` stays the standard, and a preset is chosen per visual.

The goal is a shared vocabulary: "Minimal" means the same thing on every chart type.

| Preset         | Axes          | Gridlines  | Legend     | Data labels   | For                                                                     |
| -------------- | ------------- | ---------- | ---------- | ------------- | ----------------------------------------------------------------------- |
| _(no preset)_  | both          | value axis | top        | off           | default, widest use                                                     |
| `Labelled`     | category only | off        | top        | **on**        | exact values matter more than comparison; labels replace the value axis |
| `Minimal`      | category only | off        | **off**    | **on**        | dashboard tiles, small multiples                                        |
| `Dense`        | both, 11 pt   | value axis | top        | off           | many categories, narrow marks                                           |
| `Presentation` | both, 13 pt   | value axis | top, 13 pt | **on**, 13 pt | slides, management readouts                                             |
| `Comparison`   | both          | value axis | **bottom** | off           | reading several series against each other                               |

**Availability.** `Labelled` · `Minimal` · `Dense` · `Presentation` · `Comparison` on
`columnChart`, `barChart`, `clusteredColumnChart`, `clusteredBarChart`,
`hundredPercentStacked{Bar,Column}Chart`, `waterfallChart`, `ribbonChart`, `scatterChart`.
`Labelled` · `Minimal` · `Presentation` on `donutChart`, `pieChart`, `treemap` and `funnel`.
The area and combo charts (`areaChart`, `stackedAreaChart`,
`hundredPercentStackedAreaChart`, `lineClusteredColumnComboChart`,
`lineStackedColumnComboChart`) carry those three plus `Smooth`.

### Line presets

`lineChart` has its own, because with lines the interpolation changes the statement:

| Preset        | Effect                                                                 |
| ------------- | ---------------------------------------------------------------------- |
| _(no preset)_ | straight segments, 2 px, no markers                                    |
| `Markers`     | straight segments with circle markers, for charts with few data points |
| `Smooth`      | monotoneX smoothing, when the curve matters more than single values    |
| `Step`        | steps (center), for states and rates that stay constant between points |
| `Labelled`    | markers + direct labelling, value axis off                             |
| `Sparkline`   | no axes, gridlines, legend or labels, for tiles                        |

**The default is `linear`, not `smooth`.** Power BI smooths line and area charts by
default; a smoothed curve invents values between the data points and over-/undershoots
at extrema. The theme sets `lineStyles.lineChartType: "linear"` on `lineChart` and on all
area and combo charts. If you want the curve, take `Smooth`.

> The property is `lineChartType` (`linear` · `smooth` · `step`). The JSON schema
> also lists `interpolation`, but Power BI rejects it. Check with
> `powerbi-report-author formatting describe-object lineChart lineStyles`.

### Why stacked charts get no segment labels

`Labelled`/`Minimal`/`Presentation` switch on no data labels for `stackedAreaChart`,
`hundredPercentStackedAreaChart` and both combo charts: with 12 categories × 4 series
that would be 48 labels stacked on top of each other. `labelDensity` does not help,
because Power BI ignores it for these types. `totals` carries the value instead: one label per
category. For stacked columns Power BI does this by itself.

### Preset sources

Presets are partials under `src/definitions/preset/`. One file per preset, top-level
key = preset name, formatting objects underneath:

```
src/definitions/preset/
├── labelled.json      → def.preset.labelled.{categoryAxis,valueAxis,legend,labels,…}
├── minimal.json
├── dense.json
├── presentation.json
├── comparison.json
├── sparkline.json     → everything off
└── line.json          → def.preset.line.{straight,markers,smooth,step,sparkline}
```

Wiring a preset into a visual file:

```json
"Minimal": {
    "categoryAxis": "{{def.preset.minimal.categoryAxis}}",
    "valueAxis":    "{{def.preset.minimal.valueAxis}}",
    "legend":       "{{def.preset.minimal.legend}}",
    "labels":       "{{def.preset.minimal.labels}}"
}
```

**Only set objects the visual type actually knows.** `funnel` has no ordinary
`categoryAxis`, `donutChart` no `labels.enableBackground`, `waterfallChart` no gridline
properties on the category axis, and `innerPadding` exists only where there are bars (not
on area charts). Neither the build nor the schema gate catches these;
only `powerbi-report-author validate <report>` reports them as
`PBIR_THEME_VISUAL_PROP_UNKNOWN`. Run it once after every preset change.

That is why there are side variants for types with a differing property set:
`categoryAxisBars` (with `innerPadding` for bar thickness, 10 / 20 / 35 depending on the
preset), `categoryAxisPlain` (without gridline properties, for `waterfallChart`) and
`labelsThinned` (with `labelDensity`, for `lineChart`).

### Adjust the dark variant

`src/themes/dark.json` contains only the diverging tokens; everything else is inherited from `variables.json`. Deep merge; keys starting with `_` are ignored.

### Change the canvas size

`src/visuals/page.json` → `pageSize`.

## Known pitfalls

- **Set axis and label colours explicitly.** `labelColor` in `categoryAxis`/`valueAxis` and `color` in `labels` have to be set, otherwise Power BI inherits `backgroundLight` or picks auto-contrast.
- **Tokens keep their JSON type.** `"{{borders.corners}}"` becomes the number `12`, not the string `"12"`, so numeric properties need numeric tokens.
- **6-digit hex only.** The gate's contrast parser rejects 8-digit alpha hex and reports it as a violation.
- **Do not edit `dist/` by hand.** The build overwrites it.
- **Legend position** is called `Top`, not `TopLeft`. `gridlineDashCap` only knows `none`, `round`, `square`.
- **Canvas size via theme** requires schema 2.152 / March 2026 or later.
- **Card tiles draw their own corners.** A card preset that switches the container border off draws its tile with `shapeCustomRectangle`, and a preset that does not set it inherits `"*"`. The theme sets `borders.corners` on `"*"` and on every card preset, so cards and containers have the same radius.
- **`kpi.trendline.transparency` works backwards.** It behaves as opacity: 40 draws a strong
  block of the status colour, 15 a faint tint. The theme sets 15. Checked on Desktop 2.160.
- **Card icons go into the image slot.** `Info Panel` reserves an image to the left of each
  value (`image.imageType: "imageUrl"`). The URL is set on the visual per value, and an SVG
  data URI works: the preview's `Info Panel` and the `KPI Tile Icon` cards on the Sales pipeline page use Fluent UI System Icons (MIT) in a tinted
  40 px chip. An image does not switch with the variant, so its colour must work on both card
  surfaces; the preview uses `#0D9488`, 3.7:1 on white and 4.7:1 on the dark card (the brand colour `#0F766E` drops to 3.2:1 there and looks faint).
  `Record View`'s image area is a quarter of the card width and blows an icon up, so leave it
  without one.
- **A new theme object can be ignored because of the import version.** Desktop filters a
  theme's `visualStyles` against `themeCollection.customTheme.reportVersionAtImport.visual` in
  `report.json`. If an object is newer than that version, nothing about it renders, and nothing
  reports an error. When you copy a theme into a report by script, set `visual` to the version
  Desktop writes into the report's `visual.json` files (`2.15.0` for Desktop 2.160, `2.16.0` for Desktop 2.161). Found with
  the card trend objects; see _Card trend charts_.

- **Some defaults come from Power BI's base theme.** Fluent2-CY26SU11 shows the Filter and Sort
  action buttons on tables and matrices and adds 16 px above the content of every visual
  (`spacing.spaceAbovePlotArea`). This theme switches the buttons off and sets the space to 0 on
  tables, matrices and the gauge, and to 6 px elsewhere (at 0, card and slicer titles touch the
  tile).
  To use the buttons, switch on _General → Action buttons_ on the visual. Their look comes from
  `src/definitions/table/actionButtonSection.json`: `xs` text and a 14 px icon in `text_muted` on
  the card colour with a `borders.color` hairline, and `primary` on `primary_tint` while
  selected. The state entries need `"$id": "state:default"` and so on.
- **Matrix total positions need import version 2.16.0** (Desktop 2.161). The theme sets
  `rowTotal.rowGrandTotalPosition: "Bottom"` and `subTotals.rowSubtotalsPositionV2: "Top"`. Below
  that version both are ignored and Power BI's default applies, which looks the same.

## Not controllable via a theme

- **The "Pages" pane** (page navigation on the left) and the **collapsed "Filters" bar** on the right are Power BI Service chrome. No theme reaches them. Their size follows browser zoom and Windows display scaling. Only the expanded filter pane is styleable, via `page.outspacePane` and `page.filterCard` (see `font.chrome`).
- **Treemap label colour.** `treemap.categoryLabels.color` and `treemap.labels.color`
  exist as properties but are ignored: Power BI forces auto-contrast and writes the
  labels white. The theme still sets them, in case Power BI ever respects them. Setting
  `stylePreset: 'None'` on the visual does not help either.
- **A text-only action button renders blank.** A button whose text is set but which has no
  glyph-free action icon (`clearAllSlicers`, `applyAllSlicers`) shows nothing. This holds
  without an `icon` object, with `shapeType: 'blank'`, with `placement: 'left'`, and with
  an inactive `visualLink`. Re-checked on Desktop 2.159. A button that has an icon shows only
  the icon. Put the label in the container `title` instead.
- Focus ring / keyboard focus styling
- Drillthrough styling
- Tooltip visual styling (global defaults only)
- Excluding individual pages (the theme applies to the whole report)

## Known limitations

The build gates check the theme file: its schema and the design rules above. Nothing below is covered by them. Some of them only show in Power BI itself.

**`powerbi-report-author validate` is not fully green on reports using this theme.** A report that imports it gets these findings from the CLI (0.5.0, Desktop 2.159). They are safe to ignore:

- `PBIR_THEME_VISUAL_PROP_UNKNOWN` for `padding.top/right/bottom/left` on `cardVisual` and `advancedSlicerVisual`. The card presets need these values, and the tile slicer needs its container padding at 0 so its title lines up with the dropdown slicers next to it. Both render correctly.
- `PBIR_FORMATTING_OBJECT_UNKNOWN` for `slicer.dropdown`, and `PBIR_THEME_VISUAL_UNKNOWN` for `ganttChart`. Both render correctly in Desktop 2.159; the CLI's metadata predates them.
- `PBIR_VISUAL_TYPE_UNKNOWN` for a native Gantt visual in the report, for the same reason.
- `PBIR_FORMATTING_PROP_UNKNOWN` for `categoryAxis.autoExpand` on charts with a hierarchy axis or a field parameter. It is set in the report, not the theme, and is in schema 2.159.
- 10 × `PBIR_FORMATTING_OBJECT_UNKNOWN` for the card trend objects on `cardVisual` (`trendVisualLibrary`, `lineTrendVisual`, `barColumnTrendVisual`, `cartesianTrendVisual`, `valueAxis`, `shapeMapTrendVisual` in `"*"`, plus the copies in `KPI Tile` and `Dark KPI Card`). They are in schema 2.160 and render in Desktop 2.160; CLI 0.5.0 predates them.
- 4 × `PBIR_THEME_VISUAL_PROP_UNKNOWN` for `rowTotal.rowGrandTotalPosition` and `subTotals.rowSubtotalsPositionV2` on `pivotTable`, and 2 × `PBIR_FORMATTING_OBJECT_UNKNOWN` for `actionButtonSection` on `tableEx` and `pivotTable`. In schema 2.161 and applied by Desktop 2.161; CLI 0.5.0 predates them.
- `PBIR_VCO_UNKNOWN` for `actionButtonSection` on a table or matrix with the action buttons switched on (two on the *Tables & Matrix* page). Same reason, set in the report instead of the theme.
- `PBIR_ROLE_UNKNOWN` for the role `TrendVisualCategory` on a card with a trend axis. It is the role Desktop 2.160 writes; CLI 0.5.0 predates it.
- `PBIR_SCHEMA_UNREACHABLE` when the CLI cannot download a schema, and the warning `PBIR_SLICER_HEADER_MAY_CLIP` for a dropdown slicer in an 88 px header row. Neither is about the theme.

Anything else `validate` reports is a real problem.

**Gridlines are drawn on both axes.** `categoryAxis` and `valueAxis` read the same `gridlines` group, so a bar chart gets a grid across its category axis too. Splitting the group, or overriding `gridlineShow` in `categoryAxis.json`, is the fix.

**Schema 2.159 slicer objects are in the schema but not themeable.** See [docs/parked-slicer-objects.md](parked-slicer-objects.md) for the tested behaviour and the parked JSON.

**Classic `slicer` dropdown box** (`slicer.dropdown`) is themed and verified on Desktop 2.159: `borders.color` hairline, `borders.corners` radius, `text_muted` chevron. It also needs `accentBarShow: false`; otherwise the box's default accent bar draws a darker underline over the bottom edge.
