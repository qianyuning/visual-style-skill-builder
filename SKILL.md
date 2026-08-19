---
name: visual-style-skill-builder
description: Extract an evidence-backed visual generation system from paired source-to-style images, unpaired style references, or mixed image sets; confirm the user's real task contract; build and calibrate a reusable ImageGen Skill; and prepare a clean public-release package. Use when a user wants to turn a recurring visual style into explicit render rules, dedicated risk-control engines, a constrained Variation Engine, a four-paragraph prompt compiler, reference-image policy, Anti-Identity, measurable quality gates, and a publishable target Skill. Do not use for one-off image imitation, ordinary prompt writing, or copying a single artwork.
---

# Visual Style Skill Builder v1.0

Convert visual evidence into a reusable image-generation Skill whose fixed grammar survives subject changes and whose variations remain evidence-supported. Keep source evidence, runtime rules, calibration history, and public-release files in separate layers.

## Operating Contract

Work through four user-visible gates:

1. **Gate 1 — Task Contract:** confirm inputs, delivery, modes, reference roles, hard conditions, scope, and failure priorities.
2. **Gate 2 — Style System:** extract and quantify the visual system, present a quick-read summary plus full confirmation document, and wait for approval.
3. **Gate 3 — Draft and Calibration:** create the target Skill draft, run task-realistic tests, inspect and measure results, and revise the smallest causal rule.
4. **Gate 4 — Release Confirmation:** remove draft residue, deduplicate rules, create public documentation and examples, validate the package, and issue a release decision.

Do not skip a gate because an internal analysis seems obvious. Do not install, upload, or publish the target Skill unless the user explicitly authorizes that external action.

Read [project-protocol.md](references/project-protocol.md) before creating project files. Store each style-extraction project outside this Skill folder.

## Gate 1 — Task Contract

Before full style analysis, classify each requirement as:

- `locked`: must not change, such as aspect ratio, required asset type, or a fixed reference role;
- `default`: the proposed behavior when the user does not choose;
- `open`: unresolved without blocking analysis.

Confirm:

- what future users provide;
- what every successful run delivers;
- which modes materially change input handling, prompt compilation, tool use, or output;
- what each reference controls by visual domain;
- which failures are most damaging;
- which inputs and outputs are out of scope;
- which source files are analysis-only, runtime-authorized, or redistributable.

Return the fixed Gate 1 confirmation template from `project-protocol.md`. If the user already supplied the facts, restate them instead of asking redundant questions. Ask only about missing choices that would materially change the system. Stop until the user confirms.

## Gate 2 — Style System

### Evidence and measurement

Read [style-evidence.md](references/style-evidence.md). Inventory paired, unpaired, and mixed evidence with stable IDs and shared provenance. Separate direct observation from interpretation. For pairs, compare what is retained, transformed, and discarded; for unpaired works, separate recurring style from recurring subject matter and accidents.

For every measurement, state which prompt field, Variation option, or QA decision it will control. Choose a media-appropriate segmentation method, save masks or review overlays, and distinguish physical subject, cast shadow, reflection, transparency, connector, detached accent, text, and background when relevant.

Check distributions before reporting a mean or median. If geometry, color, density, or light is multimodal, cluster it into visible families first, measure each family separately, and bind those families to Style Identity, a dedicated engine, or Variation options. Never use one cross-family median as a runtime target.

### Domain decomposition

Read [domain-decomposition.md](references/domain-decomposition.md). Choose one primary route and at most one essential secondary route:

- concrete subject construction;
- graphic and editorial composition;
- scene and spatial image;
- abstract, ornamental, and pattern system.

Let the evidence define the domain vocabulary. Require component inventories, connection grammar, repetition rules, layout roles, spatial staging, or motif systems only when they explain recurring visible construction.

### Rule classification

Classify every finding as:

- **Style Identity:** mandatory across outputs;
- **Local invariant:** mandatory inside one component, text role, image, or repeated family;
- **Variable:** an evidence-backed alternative;
- **Noise:** incidental content or presentation artifact;
- **Anti-Identity:** a visible failure condition.

Keep evidence and confidence in the Gate 2 analysis record. Cluster genuine conflicts into candidate substyles instead of averaging them. Fewer than three independent styled works without repeated paired transformation produces a preliminary model, not a finished style claim.

### Dedicated risk-control engines

Promote the one or two defining or failure-prone domains into dedicated engines. Choose from the evidence: typography, color, reference fidelity, geometry, material, density, legibility, light, or another visible system.

Each engine must define positive allowed states, relationships, measurable bounds when supported, compatibility, failure conditions, and direct inspection. A short adjective is not an engine.

### Variation Engine

Read [variation-engine.md](references/variation-engine.md). Build only axes supported by visible evidence. Keep Style Identity, local invariants, Anti-Identity, evidence IDs, confidence, and provenance outside the public runtime library.

Filter incompatible combinations before selection. Use compatible uniform choice by default; in batches, shuffle high-impact axes and draw without replacement before reuse. Lock valid user choices and vary at least two high-impact axes for a meaningfully new result. Return the recipe plus a visible-language interpretation, while compiling option IDs into renderable instructions before ImageGen.

### Reference policy

For each supported reference role define:

- `retain`: identity or content facts;
- `transform`: properties rebuilt through the target style;
- `discard`: unsupported environment, presentation, and source artifacts;
- `preserve`: source geometry or composition only when the task requires it;
- `influence`: authority by visual domain;
- `conflict`: which rule wins when the reference conflicts with Style Identity.

Separate style references from user subject references. Never reduce anatomy, composition, color, material, and light to one global reference percentage when their authority differs.

### Gate 2 delivery

Produce both:

1. a fixed `Gate 2 Quick Read` containing the style description, construction path, Style Identity, risk engine, Variation axes, decision-relevant measurements with their purpose, uncertainties, and gate conclusion;
2. a full style-system confirmation containing evidence, methods, complete rules, compatibility, reference policy, Anti-Identity, conflicts, and two visibly distinct valid recipes.

Use the templates in `project-protocol.md`. Stop until the user confirms or requests revisions.

## Gate 3 — Target Skill and Calibration

Read [target-skill-template.md](references/target-skill-template.md). Follow its concise production section pattern; the twelve mechanism checks are coverage requirements, not twelve required headings.

The target Skill must provide trigger metadata, delivery contract, minimal modes, a pixel-oriented compiler, necessary risk engines, a full constrained Variation Engine, reference handling, generation, inspection, causal correction, Anti-Identity, transparent output, and measurable quality gates.

### Four-paragraph prompt compiler

Compile every initial and correction prompt as four natural paragraphs separated by blank lines:

1. **Creative intent and visible content:** asset type, subject identity, requested action or relation, and content that must survive.
2. **Composition and hierarchy:** canvas, viewpoint, layout family, scale, placement, margins, density, reading path, text placement, or spatial relation.
3. **Stylization and production:** abstraction, construction, material, texture, typography, color, light, medium, and reproduction process.
4. **Style boundary and output:** Anti-Identity, forbidden additions, reference authority boundary, quality requirement, aspect ratio, and final asset.

Keep the same four semantic slots for targeted corrections; shorten unchanged paragraphs but do not merge them. Include only instructions that can change rendered pixels. Exclude evidence IDs, file paths, confidence, theory, unexplained option codes, test history, and QA prose.

### Calibration

Read [calibration-rubric.md](references/calibration-rubric.md). Derive tests from the confirmed task contract and cover every advertised mode. Preserve original inputs, references, normalized facts, recipe, exact four-paragraph prompts, outputs, measurements, diagnosis, and all corrections in one cumulative `test-report.md`.

Inspect at thumbnail and useful-detail scale. Measure only fields with declared runtime purpose. Revise one causal rule at a time, stop after two correction attempts unless the user asks otherwise, and treat the same soft failure across two outputs as systematic.

Keep source evidence, tests, masks, measurements, and the report outside the target Skill runtime folder.

## Gate 4 — Release Confirmation

Enter Gate 4 only after Gate 3 passes. Follow the Gate 4 protocol in [project-protocol.md](references/project-protocol.md).

Confirm name consistency, trigger scope, information ownership, runtime-only files, four-paragraph compiler, Variation selection, reference safety, public example rights, README structure, UI metadata, links, and Skill validation. Remove old names, draft suffixes, duplicated rules, absolute local paths, test-only instructions, private notes, raw style references, and unused files.

If Gate 4 changes generation behavior, modes, Variation options, reference authority, or quality thresholds, return to Gate 3 and retest. Pure renaming, deduplication, packaging, and documentation may inherit accepted Gate 3 results.

Create `release-check.md` and a public README with exactly these user-facing sections: Effect Preview, What It Does, Style Core, Usage, Directory Structure, and Quality Boundary. Do not copy full rule tables or test history into README.

Mark the result Release Candidate only after all checks pass. Installation and publication remain separate user-authorized actions.

## Final Delivery

Return links to the Gate 1 contract, Gate 2 quick read and full confirmation, Gate 3 target draft and cumulative test report, Gate 4 release package and release check, plus any generated test directories. State unresolved tolerances and whether the target Skill is uninstalled, installed, or published.
