# Gate Deliverables and Project Protocol

## Contents

- Project structure
- Gate 1 confirmation
- Gate 2 quick read and full confirmation
- Gate 3 storage and report
- Gate 4 release confirmation, README, and release check

## Project structure

Create one project directory outside the meta Skill:

```text
style-project/
├── 00-index/
│   ├── project-index.md
│   └── issue-log.md
├── 01-gate1/
│   ├── task-contract.md
│   └── reference-contact-sheet.png
├── 02-gate2/
│   ├── gate2-quick-read.md
│   ├── style-system-confirmation.md
│   ├── evidence/
│   │   ├── panels/
│   │   ├── masks/
│   │   └── review/
│   ├── measurements/
│   └── scripts/
├── 03-gate3/
│   ├── test-report.md
│   ├── test01-img/
│   ├── test01-data/
│   ├── target-skill-draft/
│   └── scripts/
├── 04-gate4/
│   ├── release-check.md
│   └── <target-skill>/
└── 99-archive/
    ├── superseded-documents/
    └── failed-analysis/
```

`project-index.md` is the single entry point. List gate status, current authoritative documents, critical images, and the next decision without copying detailed analysis.

Store each user source once and link to it with relative paths. Put superseded material with diagnostic value in `99-archive`; omit disposable caches from the formal project.

## Gate 1 confirmation template

```markdown
# Task Contract

## Future user input
[what a normal user supplies]

## Required delivery
[what every successful run returns]

## Modes
[default mode and only materially distinct optional modes]

## Locked / Default / Open
- locked: [...]
- default: [...]
- open: [...]

## Reference roles
[each reference type and the visual domains it controls]

## Failure priorities
[ordered list of most damaging failures]

## Scope boundary
[accepted and rejected inputs/results]

## Source usage status
[analysis-only / runtime-authorized / redistributable]

## Gate decision
[awaiting confirmation / confirmed / needs input]
```

Show this contract to the user before full evidence analysis. If all facts are already clear, state “confirmed from supplied requirements” and ask only for approval.

## Gate 2 Quick Read template

Present the quick read before linking the full confirmation document.

```markdown
# Gate 2 Quick Read

## One-sentence style definition
[transferable visual grammar, not subject matter]

## What the system recognized
- [3–6 immediately visible traits]

## Construction model
- primary decomposition route: [...]
- optional secondary route: [...]
- Style Identity: [...]
- dedicated risk engine: [...]
- Variation axes and what each changes: [...]

## Decision-relevant measurements
| Direction | Result | What it controls |
|---|---|---|

## Uncertainty and conflict
[low-confidence rules, missing evidence, substyles]

## Gate decision
[awaiting confirmation / revise / ready for Gate 3]
```

Numbers without a generation or QA purpose do not belong in this summary.

## Gate 2 full confirmation

The full document contains:

1. confirmed task contract and scope;
2. one-sentence style definition;
3. evidence inventory, exclusions, sufficiency, and source usage status;
4. measurement and review methods;
5. decomposition route and construction grammar;
6. Style Identity and local invariants;
7. dedicated risk-control engine(s);
8. complete analysis-stage Variation Engine and compatibility;
9. reference policy;
10. Anti-Identity;
11. low-confidence claims, conflicts, and candidate substyles;
12. two valid recipes differing on at least two high-impact axes;
13. request for confirmation.

Stop at Gate 2 until confirmed.

## Gate 3 storage and report

Use the cumulative report and round naming in [calibration-rubric.md](calibration-rubric.md). Keep test inputs in the report instead of creating separate `input.md` files. Later manual Prompt tests remain in Gate 3 as a new `testNN-img` / `testNN-data` round and append below the existing report.

## Gate 4 Release Confirmation

Enter only after Gate 3 passes.

### Behavior-change decision

- If release edits change generation behavior, modes, prompt semantics, Variation options, reference authority, or quality thresholds, return to Gate 3.
- If edits only rename, remove duplication, relocate unique authorities, package files, regenerate metadata, or write public documentation, inherit accepted Gate 3 tests.

### Final checks

1. **Identity:** folder name, frontmatter name, README invocation, `agents/openai.yaml`, and default prompt agree.
2. **Trigger:** description states inputs, output, positive use cases, reference mode, and critical exclusions.
3. **Runtime files:** include only execution-critical Skill files, authorized assets, and public examples.
4. **Unique authority:** no detailed rule is duplicated across `SKILL.md` and references.
5. **Prompt compiler:** initial and correction prompts use the required four semantic paragraphs.
6. **Variation:** every runtime axis affects visible pixels; compatibility is executable; analysis evidence, confidence, provenance, and unexplained weights are removed.
7. **Reference safety:** raw style evidence is absent unless runtime use and redistribution are both authorized.
8. **Examples:** public rights are known; outputs match supported triggers; no private user material remains.
9. **UI metadata:** `agents/openai.yaml` matches the release Skill.
10. **Mechanical validation:** validate YAML, folder naming, Markdown links, images, scripts, references, and search for old names, draft versions, test IDs, evidence IDs, absolute local paths, and unused files.

### README structure

Create a minimal public README with exactly:

1. **Effect Preview:** a few redistributable representative results.
2. **What It Does:** 3–5 bullets covering input, modes, main output, and reference behavior.
3. **Style Core:** stable visible characteristics understandable without internal methodology.
4. **Usage:** the shortest `$skill-name` examples and optional Prompt-only instruction.
5. **Directory Structure:** only files that exist in the release package.
6. **Quality Boundary:** input scope, reference authority, hard visual requirements, and Anti-Identity.

Do not copy full Variation tables, numeric baselines, test history, installation essays, or design process into README.

### Release check template

```markdown
# Gate 4 Release Check

Status and date.

## Release target
[name, version, inherited calibration rounds, installation state]

## Final checks
[check / result table]

## Editorial audit
[removed duplication, unused content, private evidence, old names]

## Retained tolerances
[known model variance or provisional boundaries]

## Release decision
[failed / return to Gate 3 / Release Candidate]
```

Installation, upload, repository publication, and overwriting an installed version require separate explicit authorization.
