# Target Visual Skill Structure Protocol

Write a concise production Skill, not a methodology report. The twelve mechanism checks are functional coverage, not required headings.

## Contents

- Information ownership and section pattern
- Metadata, delivery, modes, and four-paragraph compiler
- Risk engine, Variation Engine, and reference handling
- Workflow, quality, twelve-mechanism coverage, and draft folder

## Information ownership

Give every rule one authoritative home:

- `SKILL.md`: trigger-time decisions, delivery contract, modes, prompt compiler, reference routing, generation loop, correction, QA, and output;
- `references/style-model.md`: Style Identity, local invariants, measurable baselines, dedicated engine rules, reference policy, and Anti-Identity;
- `references/variation-library.md`: runtime option instructions, compatibility, exclusions, and selection protocol;
- optional domain or risk references: only when their detail would overload `SKILL.md`;
- `assets/`: only redistributable runtime assets or approved public examples;
- `scripts/`: only repeated deterministic operations that were executed and verified.

Keep evidence matrices, source references, confidence, masks, measurements, test images, and `test-report.md` in the external project archive. Do not package them as runtime documentation.

## Adaptive section pattern

Use headings that match the target workflow. A reliable pattern is:

```text
---
name: target-skill-name
description: ...
---

# Target Skill

[opening delivery contract]

## Mode Policy
## First Steps
## Prompt Compiler
## [Dedicated Risk Engine, if needed]
## Variation Engine
## Workflow
## Quality Gate
## Default Output
```

Merge short sections or add a domain-specific engine when it improves execution. Do not create twelve headings to mirror the methodology checklist.

## Frontmatter and UI metadata

Use only `name` and `description` in frontmatter. The description must state:

- what users provide;
- what the Skill produces;
- positive visual identity and supported use cases;
- the most important negative scope boundary.

Generate `agents/openai.yaml` with a human-readable display name, a 25–64 character short description, and a one-sentence default prompt that explicitly invokes `$target-skill-name`.

## Opening delivery contract

State the complete default result immediately: interpretation, recipe, actual prompt, generated raster image, validation, and saved path when generation is promised. Prevent the Skill from stopping after analysis or prompt writing unless the user requests Prompt only.

## Modes

Prefer one default mode. Add a mode only when it changes accepted inputs, reference authority, prompt compilation, tool execution, required output, or quality gate. Minor style choices belong in the Variation Engine.

## Four-paragraph prompt compiler

Compile every initial generation and correction prompt as exactly four natural paragraphs separated by blank lines:

1. **Creative intent and visible content:** asset type, subject identity, required content, action, relationship, and reference-derived facts that must survive.
2. **Composition and hierarchy:** canvas, viewpoint, layout family, width, height, scale, placement, margins, density, reading path, text position, and spatial relations.
3. **Stylization and production:** abstraction, component treatment, material, texture, typography, color roles, light, medium, and reproduction process.
4. **Style boundary and output:** Anti-Identity, forbidden additions, reference authority limit, quality requirements, aspect ratio, and final asset.

Omit irrelevant fields without collapsing the four semantic slots. A correction may shorten stable paragraphs but must not merge them.

Never compile file paths, evidence IDs, confidence, theory, source-specific commentary, unexplained option codes, test history, or internal QA language. Translate every recipe choice into visible instructions.

## Dedicated risk engine

Name the engine after the actual fragile domain. Define positive roles and allowed states, relationships, hierarchy, supported numeric bounds, compatibility, failure conditions, and direct inspection. Use negatives only for true style-breaking failures.

## Variation Engine

Create only evidence-supported axes. The public runtime library contains renderable instruction, compatibility, and exclusions; it does not contain source evidence, confidence, provenance, analysis status, or unexplained weights.

Apply user locks, remove forbidden combinations, choose uniformly among compatible options by default, and use no-replacement selection on high-impact axes for batches. A new direction normally differs on at least two high-impact axes.

## Reference handling

For each reference-guided mode record `retain`, `transform`, `discard`, `preserve`, `influence`, and conflict priority before prompt compilation. Assign authority by visual domain instead of one global reference percentage.

When the domain contains a multi-part subject, define the semantic subject unit from attachment, containment, shared base, construction, or presentation intent. Preserve or transform that unit according to the confirmed task contract rather than splitting it by generic object class.

Do not package style source references unless runtime use is necessary and redistribution is authorized. Prefer a complete written style model.

## Bounded workflow

1. Determine mode and normalize visible facts.
2. Identify subject units, content roles, and reference authority.
3. Select a compatible Variation recipe.
4. Compile the exact four-paragraph prompt.
5. Generate the promised image.
6. Inspect at thumbnail and useful-detail scale.
7. Measure only supported gates with declared purpose.
8. Correct one causal domain and regenerate at most twice unless the user requests more.
9. Return the accepted image, actual prompt, recipe, validation, and saved path.

## Quality and Anti-Identity

Check delivery, task fidelity, Style Identity, selected recipe, composition, construction, material, risk-engine compliance, reference behavior, Anti-Identity, and output completeness. Use numeric thresholds only when the evidence and measurement method support them. Record bounded model variance rather than rewriting successful unrelated domains.

Exclude the nearest plausible wrong visual categories and recurring model behaviors, not an arbitrary catalogue of disliked aesthetics.

## Twelve-mechanism coverage

Before Gate 3 delivery, verify collective coverage of:

1. trigger metadata;
2. task and delivery contract;
3. minimal mode policy;
4. pixel-oriented prompt compiler;
5. applicable first-principles render fields;
6. dedicated high-risk engine;
7. stable four-paragraph prompt interface;
8. complete constrained Variation Engine;
9. generation and inspection workflow;
10. Anti-Identity;
11. transparent output with actual prompt and recipe;
12. measurable quality gate.

## Draft folder

```text
<target-skill-draft>/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── style-model.md
    ├── variation-library.md
    └── [optional-risk-engine].md
```

Gate 3 reports and test assets remain beside this folder in the project archive. Gate 4 creates the separate public release package and README.
