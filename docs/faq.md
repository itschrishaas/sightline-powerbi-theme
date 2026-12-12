# FAQ

The documentation site shows the same answers.

## Why not …?

**… use Power BI's _Customize theme_ dialog, or edit a theme JSON by hand?**
The dialog covers colours, fonts and a few visual defaults. It has no presets and no dark
variant. A hand-written theme for 45 visual types runs to thousands of lines, and a light and a
dark copy of it drift apart with the first fix.

**… use an online theme generator?**
Generators are good for picking colours. Put the colours you like into `src/variables.json` and
the build tells you which ones are readable. You also get the dark variant and the presets.

**… drop shadows and rounded bars?**
Power BI draws shadows coarsely and cannot round the corners of bars. Cards are separated by a
thin border instead.
