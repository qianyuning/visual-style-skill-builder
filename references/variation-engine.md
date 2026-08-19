# Evidence-Locked Variation Engine

The Variation Engine creates visible diversity inside one stable Style Identity. It is a full runtime system, not a subsection of layout analysis.

## Build only supported axes

Create the smallest set of axes that explains recurring alternatives, usually 4–7 axes with 3–6 options each when the evidence supports that breadth. Typical roles include:

- layout or spatial family;
- subject treatment or assembly;
- image or attention anchor;
- material or fabrication process;
- typography behavior;
- color or light state;
- surface or reproduction treatment;
- narrative or symbolic device.

Do not force every role into every style. An axis is valid only when it visibly changes the generated grammar while preserving Style Identity.

## Keep invariants outside

Do not randomize:

- core canvas behavior;
- mandatory hierarchy or component relation;
- defining material or reproduction process;
- fixed color relationships;
- local repetition invariants;
- critical quantitative bounds;
- Anti-Identity.

If an option appears in nearly every output and cannot be omitted without losing the style, it belongs in Style Identity or a local invariant, not the engine.

## Analysis record versus runtime library

During Gate 2, keep option evidence, confidence, conflicts, and origin in the private analysis record. Before public release, compile only executable content into the target Skill.

Analysis record:

| ID | Axis | Visible option | Evidence | Confidence | Conflicts | Candidate status |
|---|---|---|---|---|---|---|

Runtime library:

| ID | Option and renderable instruction | Compatible with | Excludes |
|---|---|---|---|

Do not publish evidence IDs, source-image provenance, confidence, analysis status, or runtime selection weights inside the target Skill. Those fields explain extraction but do not change output pixels.

## Compatibility model

Record:

- **Recommended:** repeated or strongly coherent pairings;
- **Neutral:** valid combinations without direct support;
- **Forbidden:** combinations that break hierarchy, overload the image, duplicate one dominant role, or violate Identity.

Prevent two options from competing for the same dominant function unless that tension is itself evidence-supported.

## Selection protocol

1. Apply Style Identity, local invariants, and Anti-Identity.
2. Lock explicit user choices when compatible.
3. Remove forbidden combinations.
4. Select uniformly from the remaining compatible options by default.
5. In multi-image batches, shuffle high-impact axes and draw without replacement before reuse.
6. Prefer a recipe that differs from recent accepted results on at least two high-impact axes.
7. Translate every ID into visible prompt language.
8. Return the complete recipe and one-sentence visible interpretation.

Use a non-uniform default only when the user explicitly requires a distribution or repeated visual evidence proves that frequency itself is part of the style. Encode that choice as a named selection policy, not unexplained option weights.

## Recipe format

```text
layout=A2 / treatment=B1 / material=C3 / type=D2 / color=E1 / light=F2
```

Option IDs are records for reproducibility, not ImageGen instructions.

## Diversity test

A meaningfully new result normally differs on at least two high-impact axes and remains recognizable as the same style. Changing only color, texture, position, or a minor accent does not count unless that variable is the defining mechanism.

## Extension rule

Do not add an option to rescue one failed image. Add a new option only when repeated calibration, new evidence, or explicit user approval demonstrates that it expands the system without weakening Style Identity. Re-enter Gate 3 after changing runtime axes or compatibility.
