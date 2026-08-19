# Gate 3 Calibration and Test Report

## Contents

- Test selection and round storage
- Per-test record and report template
- Scoring and visual inspection
- Causal revision and Gate 3 pass

## Test selection

Derive tests from the confirmed task contract. Do not impose one universal trio on every visual Skill.

Cover:

- one canonical request;
- one structurally different in-scope request;
- every advertised mode at least once;
- single-reference and multi-reference behavior when supported;
- one boundary or out-of-scope trigger when scope confusion is plausible.

Use the same inputs when comparing a revised Skill against an earlier version.

## Round storage

Use one cumulative report and one image/data directory per round:

```text
03-gate3/
├── test-report.md
├── test01-img/
├── test01-data/
├── test02-img/
├── test02-data/
└── target-skill-draft/
```

Do not create one folder per test case. Name images with test ID, iteration, and state, such as `t01-01-initial.png`, `t01-02-correction.png`, and `t01-03-final.png`.

Keep user reference images once in the relevant round directory and link to them from the report. Store masks, measurements, and review overlays in `testNN-data`.

## Record every test

Preserve:

- original user input and reference links;
- normalized facts, retained units, transformed domains, and discarded details;
- selected mode and complete Variation recipe;
- exact initial four-paragraph prompt;
- every generated output;
- visual inspection and purpose-bound measurements;
- smallest causal diagnosis;
- every exact four-paragraph correction prompt;
- final acceptance, scores, and declared tolerances.

Do not replace exact prompts with summaries. Keep failed and intermediate artifacts when they explain a rule revision.

## Test Report template

```markdown
# Test Report

Status, date, target Skill version, and installation state.

## Test Round NN

### Test matrix
[input, mode, purpose, recipe, accepted output, pass state]

### Measurement method
[only methods used in this round; state what each metric controls and what was excluded]

### T01 — [test name]

#### Input and references
[original input and inline relative image links]

#### Normalized facts
[retain, transform, discard, preserve, reference authority]

#### Results overview
[inline initial → correction 01 → correction 02 → final images]

#### Initial generation prompt
[actual four paragraphs]

#### Initial diagnosis
[visible failure + measurement evidence + smallest causal rule]

#### Causal correction 01
[actual four paragraphs + result + remeasurement]

#### Final measurements and scores
[decision-relevant data, 1–5 scores, tolerance, accepted or failed]

### Boundary tests
[correct reject or redirect behavior; no image required when rejection is correct]

### Round conclusion
[passed rules, systematic failures, revised rules, tolerances, next gate]
```

Each image must appear inside Markdown. Keep chronological image, prompt, diagnosis, and measurement order aligned. Continue later rounds below the same report instead of creating a new report.

## Scoring

Score 1–5 and mark non-applicable fields:

| Criterion | Passing behavior |
|---|---|
| Task fidelity | required content and intent remain correct |
| Style Identity | fixed style remains recognizable |
| Construction or composition | structure, hierarchy, density, and relations follow the extracted grammar |
| High-risk variable | dedicated engine keeps the fragile domain inside its bounds |
| Variation validity | recipe uses supported compatible options |
| Difference | outputs vary on at least two high-impact axes when diversity is intended |
| Reference behavior | references influence only declared domains |
| Anti-Identity | no hard prohibited visual behavior appears |
| Delivery | required image, prompt, recipe, files, and notes are returned |

Require at least 4/5 for task fidelity, Style Identity, high-risk control, and delivery. Any task-contract or hard Anti-Identity violation fails the test.

## Visual inspection

Inspect:

- **thumbnail scale:** focal hierarchy, composition family, color dominance, density, negative space, and reading path;
- **useful detail:** texture, type, edge behavior, component connections, material, rendering artifacts, and reference leakage.

Use measurement overlays where automatic segmentation may be wrong. A numeric result does not override a visibly incorrect mask.

## Causal revision

Classify the smallest cause:

- trigger or task contract;
- input normalization;
- Style Identity or local invariant;
- dedicated engine;
- Variation option or compatibility;
- prompt paragraph or wording;
- reference authority;
- Anti-Identity omission;
- model variance despite explicit rules.

Revise one cause at a time. Treat the same soft failure across two outputs as systematic. Stop after two corrections unless the user asks for more.

## Gate 3 pass

Pass Gate 3 only when every advertised mode has an accepted test, fixed identity and task fidelity reach 4/5 or higher, no hard Anti-Identity failure remains, reference authority behaves correctly, and three or more outputs can differ visibly while remaining one style system.

Keep this report, tests, evidence, and measurements outside the target Skill runtime folder. Gate 4 may select redistributable outputs as public examples without copying the full calibration archive.
