# Style Evidence and Measurement Protocol

## Contents

- Evidence inventory and sufficiency
- Evidence matrix and measurement contract
- Media-aware segmentation
- Geometry, distribution, color, and light
- Construction, paired transformation, risks, and reference policy

## Evidence inventory

Assign stable IDs to individual works and retain shared contact-sheet or screenshot provenance so panels are not mistaken for independent sources. Record source resolution, crop, compression, and presentation artifacts.

Record usage status independently from visual evidence:

- `analysis-only`: may inform extraction but must not enter runtime or the public package;
- `runtime-authorized`: may be supplied during authorized execution but is not automatically redistributable;
- `redistributable`: may enter public examples or assets under known permission or license.

Never infer redistribution rights from the fact that an image was supplied for analysis.

## Sufficiency

- Fewer than three independent styled works without repeated paired transformation produces a **preliminary** model.
- A small consistent paired set can support transformation rules more strongly than a larger unpaired set.
- Request more evidence or narrow the target Skill when a core field remains low-confidence.
- Split high-impact conflicts into candidate substyles instead of expanding ranges until contradictions disappear.

## Evidence matrix

Keep observation separate from interpretation.

| Field | Direct observation | Measurement | Interpretation | Evidence | Class | Confidence | Counter-evidence |
|---|---|---|---|---|---|---|---|

Use only applicable fields:

- canvas, frame, margins, grid, and spatial depth;
- attention anchor, focal count, hierarchy, and directional flow;
- subject treatment, recognizability, abstraction, repetition, distortion, crop, and omission;
- construction, component relations, material, overlap, transparency, edges, and support;
- typography and graphic marks as visible form;
- color roles, hue/value/chroma, area share, contrast, and adjacency;
- surface and reproduction process;
- light, shadow, atmosphere, and perspective;
- mood, symbolism, restraint, and narrative distance;
- Anti-Identity and recurring model failures.

Class each finding as `Style Identity`, `Local invariant`, `Variable`, `Noise`, or `Anti-Identity`. Confidence belongs in this analysis record, not in the public runtime Variation Library.

## Measurement contract

Do not measure a property merely because it is easy to compute. For every metric declare:

1. the visible property being measured;
2. the segmentation or sampling method;
3. exclusions and uncertainty;
4. the prompt field, Variation option, or QA decision it will control.

If a number does not affect generation or validation, omit it from the style system.

## Media-aware segmentation

Choose the method after identifying the medium:

- **Photography:** prefer semantic or instance segmentation over pure background-color difference. Separate physical subject, cast shadow, reflection, transparency, connector, detached accent, and background. Soft gradients, vignette, paper grain, and lighting falloff are not foreground by default.
- **Flat graphic or illustration:** color or alpha segmentation may work, but record threshold, anti-alias handling, line weight, and near-background elements.
- **Typography-led work:** identify text roles and image blocks separately; do not merge all non-background pixels into one subject.
- **Collage or layered media:** retain layer roles, overlap order, torn edges, frames, and transparent masks when they control the style.

Save masks, boxes, or review overlays. Visually review low-salience, transparent, thin, or near-background elements. Use manual correction only when documented and necessary.

## Geometry metrics and their purpose

Use several complementary metrics rather than one box-area number.

| Metric | Definition | Runtime purpose |
|---|---|---|
| `primary_cluster_bbox` | tight box around the physical main visual relationship, excluding cast shadow | overall scale and margins |
| `narrative_extent_bbox` | main cluster plus connectors or detached accents that change reading direction | reading path and semantic reach |
| `solid_foreground_area_ratio` | physical foreground pixels divided by canvas pixels | visual weight |
| `primary_bbox_fill_ratio` | physical foreground pixels divided by primary box area | compact, sparse, linear, or branch-like density |
| `width` / `height` | direct normalized span | orientation and reliable scale control |
| `center` / `margins` | normalized location and edge spacing | placement and negative-space distribution |
| `primary_secondary_ratio` | relative area, height, width, or thickness of hierarchy levels | multi-subject hierarchy |
| `repeat_interval` | normalized spacing between repeated units | rhythm and repetition density |

Compile geometry with at least one direct linear span plus visual weight and density. Use box area as a cross-check, never as the sole scaling instruction.

## Distribution-first analysis

Before reporting a mean, median, or range:

1. inspect the distribution and the corresponding images;
2. test whether visible families explain multiple peaks or wide variance;
3. cluster by visible grammar when the grouping is meaningful;
4. calculate ranges inside each family;
5. bind each family to Style Identity, a dedicated engine, a substyle, or a Variation option.

Do not merge compact objects, planar spreads, vertical stacks, and airy diagonals into one composition median. Do not merge distinct color/light states into one global HSL target.

## Color and light analysis

Analyze color by visible role, not only by whole-image palette:

- background or field;
- primary subject;
- secondary subject or component family;
- connector, mark, type, or accent;
- shadow and highlight behavior.

Record HSL or perceptual color space, area share, contrast, and adjacency when these control the style. When color distributions are multimodal, define discrete color states or an exact palette library and measure each state separately.

For photographic backgrounds, exclude the foreground mask and documented shadow/highlight tails before sampling. A whole-set HSL median may describe the dataset but must not become a runtime color target. Bind each chosen state to perceptual language and its supported numeric range or swatch.

Treat exact HSL, RGB, or perceptual-space coordinates as post-generation acceptance evidence, not as a reliable single-shot ImageGen controller. Compile both perceptual color language and the measured target. If the result misses the selected state, correct the color/light domain only, keep successful composition and content stable, and stop after the bounded retry rather than chasing exact numbers indefinitely.

## Construction evidence

Use this table only when components, text blocks, motifs, or repeated structures visibly carry the style:

| Element family | Role | Form | Count or hierarchy | Invariance | Allowed change | Internal treatment | Connection | Evidence | Confidence |
|---|---|---|---|---|---|---|---|---|---|

Possible repetition modes:

- exact repeated master;
- mirrored or rotated master;
- one family with bounded scale change;
- rule-based variation;
- free variation.

Do not impose modular construction on continuous painterly or photographic behavior.

## Paired transformation

| Pair | Retained | Transformed | Discarded | Spatial change | Material change | Type/color change | Confidence |
|---|---|---|---|---|---|---|---|

Repeated transformations carry more weight than resemblance in one final image. Reject exact composition, unique object arrangement, signature, logo, caption, or incidental motif as reusable Style Identity unless repeated evidence proves a broader grammar.

## Risk register

| Risk | Why it may fail | Evidence | Dedicated engine needed | Direct inspection |
|---|---|---|---|---|

Promote only the highest-risk one or two visible systems into dedicated engines.

## Reference policy evidence

For each supported reference role record retained facts, transformed properties, discarded details, source geometry authority, influence by visual domain, conflict priority, and usage status. Keep this evidence record outside the public target Skill; compile only operational reference instructions into runtime files.
