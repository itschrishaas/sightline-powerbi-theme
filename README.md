# Sightline

[![build](https://github.com/itschrishaas/sightline-powerbi-theme/actions/workflows/build.yml/badge.svg)](https://github.com/itschrishaas/sightline-powerbi-theme/actions/workflows/build.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A Power BI report theme in light and dark. It styles every visual type, has named presets for
charts, cards, slicers and tables, and the build rejects colours that fail WCAG contrast.

![Sales dashboard on the light theme](docs/img/sales-performance.png)

![The same dashboard on the dark theme](docs/img/sales-performance-dark.png)

## Install

Download [`theme.json`](https://github.com/itschrishaas/sightline-powerbi-theme/releases/latest/download/theme.json)
(light) or [`theme.dark.json`](https://github.com/itschrishaas/sightline-powerbi-theme/releases/latest/download/theme.dark.json)
(dark) from the [latest release](https://github.com/itschrishaas/sightline-powerbi-theme/releases/latest).
In Power BI Desktop, open **View → Themes → Browse for themes** and pick the file.

The release also has `Sightline-Preview.pbix`, the preview report with its data, so you can
click through every visual before you put the theme on your own report.

The theme sets a 1920×1080 page and is tested with Power BI Desktop 2.160.

## Screenshots

All of these come from the preview report, with no formatting on the visuals beyond a preset name.

|                                                                      |                                                                  |
| -------------------------------------------------------------------- | ---------------------------------------------------------------- |
| ![Product mix page](docs/img/product-mix.png)                        | ![Sales pipeline page](docs/img/sales-pipeline.png)              |
| KPI tiles with trend lines, a scatter chart and field-parameter tabs | A funnel, stage conversion and a table                           |
| ![Card presets](docs/img/cards.png)                                  | ![Table and matrix presets](docs/img/tables.png)                 |
| Every card preset, plus the gauge and the KPI visual                 | Tables and matrices, one of them sharing a card with a bar chart |
| ![Slicers](docs/img/slicers.png)                                     | ![Button slicer and card presets](docs/img/style-presets.png)    |
| List, tile, dropdown and date slicers                                | Button slicer presets and cards with a trend chart               |
| ![Line and area charts](docs/img/charts.png)                         | ![Gantt page](docs/img/gantt.png)                                |
| Line, area and ribbon charts, one preset each                        | The native Gantt chart with icon cards                           |
| ![Maps](docs/img/maps.png)                                           | ![Product mix on the dark theme](docs/img/product-mix-dark.png)  |
| Azure Maps with a section header                                     | The product mix page on the dark theme                           |

## Presets

Chart presets mean the same thing on every chart type: `Minimal` for a chart next to a bigger
one, `Labelled` when people need to read values, `Dense` for many categories, `Comparison` for
two series, `Presentation` for slides. Line charts also have `Markers`, `Smooth`, `Step` and
`Sparkline`. Cards, slicers, buttons, shapes and tables have their own presets, listed in the
[reference](docs/reference.md#chart-style-presets).

Pick a preset in the format pane under **Style presets**.

## Change the colours

You need Node.js 22 or later.

```bash
npm install
npm run build
```

Colours and sizes are tokens in [`src/variables.json`](src/variables.json), with the dark values in
[`src/themes/dark.json`](src/themes/dark.json). The build checks both variants against
Microsoft's theme schema and a design linter that measures contrast, looks for duplicate palette
colours and checks the card borders and the type scale. If a check fails, `dist/` stays as it was
and the error names the token, the measured value and the limit.

The preview report is [`pbi/Preview.pbip`](pbi). Open it in Power BI Desktop and click
**Refresh** once, because the data cache is not in the repository. Clone to a short path:
Windows stops at 260 characters, and Desktop then reports a missing `visual.json` that is
actually there.

If you edit the theme with Claude Code or another coding agent, [`CLAUDE.md`](CLAUDE.md) (or
[`AGENTS.md`](AGENTS.md)) has the build loop and the Power BI quirks that pass every check and
still do not render.

## Documentation

- [Documentation site](https://itschrishaas.github.io/sightline-powerbi-theme/)
- [Reference](docs/reference.md): tokens, checks, template syntax, every preset, known limits
- [FAQ](docs/faq.md): why tokens instead of the theme dialog, why no drop shadows, and similar
- [Changelog](CHANGELOG.md)

## Contributing

Issues and pull requests are welcome. Run `npm run build` before you open a PR; CI checks that
`dist/` matches the sources. For a change people can see, attach a before and after screenshot
from the preview report.

## License

[MIT](LICENSE)
