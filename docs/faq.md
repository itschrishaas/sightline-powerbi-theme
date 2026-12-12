# FAQ

Questions people ask about how Sightline is built. The documentation site shows the same answers.

## Why not …?

**… edit a theme JSON by hand, or use Power BI's _Customize theme_ dialog?**
The dialog covers colours, fonts and a few visual defaults. It has no presets, no per-object
styling and no dark variant. A hand-edited file for 45 visual types runs to thousands of
lines. A light and a dark copy of it drift apart with the first fix.

**… use an online theme generator?**
Generators are good for picking colours. Sightline is about what comes after: contrast that is
checked rather than hoped for, a dark variant from the same source, and presets per chart type.
If you like a generator's palette, put its colours into `src/variables.json` and let the gate
tell you which ones are readable.

**… Style Dictionary or the W3C design-token format?**
The tokens are the small part, about a hundred values in one JSON file. The real work is
mapping them onto Power BI's objects for 45 visual types, and a token pipeline would still need
that mapping. If your organisation already exports tokens, write them into `src/variables.json`.

**… a template engine such as Handlebars, Jsonnet or CUE?**
The templates are plain JSON in which a value can be `"{{token.path}}"`. The resolver keeps
the token's JSON type (numbers stay numbers, colour objects stay objects) and stops on unknown
tokens, cycles and duplicate keys with the file and path. It is about 160 lines in
[`scripts/lib/tokens.js`](scripts/lib/tokens.js), and the only runtime dependency of the
whole build is Ajv for the schema check.

**… put everything in the `*` wildcards?**
Shared objects do live there: the base font in `visualStyles["*"]["*"]["*"]`, and the axes,
legend and container chrome in `visualStyles["*"]["*"]`. A visual file only states what differs.
Data labels stay per visual, because their shared default (`show: false`) would also hide the
labels of treemaps, maps and gauges. The move was checked by comparing screenshots of every
preview page before and after; they were pixel-identical. See
[Wildcards](docs/reference.md#wildcards-what-lives-where).

**… APCA instead of WCAG 2 contrast?**
WCAG 2.x is the standard that accessibility rules such as EN 301 549 and Section 508 point
to. APCA is still a draft for WCAG 3. The thresholds are in one place
(`FLOOR` in `scripts/lint-design.js`) if you need different ones.

**… drop shadows and rounded bars, like the web UIs this is modelled on?**
Power BI renders shadows coarsely and has no corner radius for bars. Cards are separated by a
hairline instead, and the design gate rejects a global shadow.

**… a `.pbix` for the preview?**
The repository keeps the preview as a Power BI project (PBIP), because PBIP is text and a change shows up as a readable diff in a pull request. Every release also attaches `Sightline-Preview.pbix` with the data included, for people who only want to look.
