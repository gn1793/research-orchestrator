# Draw and verify the model

## Choose a layout from the computation

Start with the stage record. Use the overview to explain the prediction and expand only the modules needed to understand it. Match the same module ID in both panels, the caption and the text. A simple path can fit in one panel.

- Follow a single stream top to bottom. Align parallel streams in columns, show the fusion operator and keep the input labels distinct.
- For encoder–decoder models, preserve cross-connections and masks. For iterative models, label the feedback state, repeat count or stopping condition and weight sharing. Keep the time axis distinct from network depth.
- For trees and ensembles, label predicates, alternative routes and aggregation. Use multiple panels or pages when a full graph would make labels unreadable. At computational detail, preserve each operation and call site relevant to the question.
- Place actual shapes and axis names on important edges. Use explicit merge operators, branch predicates and junctions. Connect every consumer of a mask or use matching named ports. Mark conditional or unverified paths in words. A line crossing without a junction conveys no data exchange.

## Visual grammar

Use neutral blocks for inputs and outputs, blue for projections, amber for the focal module or activation, and a border or repeat label for a group. Use dark arrows for the main path, green for a condition and purple for a residual connection. Label the roles so they survive grayscale printing. A dotted line indicates training-only flow. Combine that pattern with the appropriate role color when both apply. Update the legend to match only visible edges. Position skip routes outside the main column. Do not cover labels with connectors.

## Produce only the chosen artifacts

Use a fresh output directory for each model and version. Work on copies. The two editable templates illustrate the same fictional classifier. Replace its entire graph, names, dimensions, formulae, branch labels, captions and claims. Keep styles and useful layout primitives. Remove irrelevant nodes, examples, claims and legend keys. Escape user-supplied text for the target format. Never insert raw source code into TeX commands or SVG markup.

- **Diagram.** Copy [architecture.tex](../assets/architecture.tex). Use relative anchors, positioning and fit groups. Resize or wrap long labels. The example's `\ShowTrainingfalse` hides its auxiliary branch and legend entry. Update any related explanation when omitting the branch.
- **Illustrated report.** Also copy [model_analysis.tex](../assets/model_analysis.tex). Build the figure first. The report includes `architecture.pdf` from the same build. Caption the panels, explain only the consequential operations and add precise evidence locators. Prefer one readable page for small models.
- **Text only.** Use prose or Markdown by default. For a requested text-only PDF, copy only the report template, set `\IncludeDiagramfalse`, replace the prose and remove panel references. Skip the figure build.
- **Fonts.** Select fonts for the actual scripts used. Set `\Koreantrue` for Korean prose and verify the installed font has the required glyphs. For localized diagram labels change the figure's sans font separately. A missing report font need not block an English diagram.

## Compile and inspect

Use a fresh temporary build directory containing only the edited, reviewed source files and their required local assets. Check XeLaTeX, the packages used by the selected templates (including TikZ and standalone for the figure) and font availability. Keep shell escape disabled. Run only the commands for the chosen format from that directory.

```sh
xelatex -no-shell-escape -halt-on-error -file-line-error -interaction=nonstopmode architecture.tex
xelatex -no-shell-escape -halt-on-error -file-line-error -interaction=nonstopmode model_analysis.tex
```

Check each exit status before continuing. Rerun when references require another pass. Inspect the log for missing characters, font substitutions, overfull boxes, unresolved references or citations and duplicate labels. Fix relevant warnings. Confirm the requested PDFs are new, nonempty and open correctly. Never substitute an earlier PDF after a failed build.

Render every page using an available PDF viewer or a renderer such as `pdftoppm -scale-to 1800 -png architecture.pdf figure`. Check the standalone figure and its scaled placement, reading order, arrow endpoints, clipping, line crossings, glyphs and legend. Reconcile every panel, equation and shape against the stage record. Correct and render again when necessary. Keep logs and preview images outside the delivered files.

If PDF compilation is unavailable, retain any requested editable TeX and supply a standalone editable SVG for a figure and Markdown with LaTeX equations for a report, as applicable. Use a viewBox, editable text, explicit stroke and fill attributes, arrow markers and no external dependencies. Render and inspect the SVG too. Distinguish successful generation from visual inspection. Report missing formats or unverified layout precisely. A preview failure alone does not invalidate a readable PDF.
