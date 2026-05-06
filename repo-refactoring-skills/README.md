# Repository refactoring skills

This repository holds **Agent Skills** (instruction sets for AI assistants) and **design context** for preparing codebases—especially mixed portfolios of internal and open-source work—for **high-quality public publication** (for example, GitHub or portfolio review).

> **Portfolio snapshot:** Included in **[gnarly-skills-stack](https://github.com/anthonyjohn17/gnarly-skills-stack)** ([John Anthony (@anthonyjohn17)](https://github.com/anthonyjohn17)).

The skills are **documentation and process artifacts**, not a runnable CLI. They are meant to be installed or referenced from tools that load skill definitions (for example Cursor, Claude Code, or similar), or copied into a project’s own `.cursor/skills` or agent skill directories.

---

## What problem this solves

Across many repositories (roughly 10–15 in the original design brief), teams often need to:

1. **Understand** a codebase end-to-end before changing it.
2. **Normalize identity and noise** (legacy branding, marketing fluff, unsafe renames) **without** violating licenses or attribution.
3. **Re-document** the system from what the code actually does.
4. **Validate** publication readiness with explicit criteria—not only “looks clean.”

This bundle encodes that workflow as **repeatable skills** with clear outputs, **human review gates**, and **rerun/idempotency** expectations.

---

## Design principles (from the bundled context)

- **Renovation, not erasure**: strip noise and re-author narrative while **preserving** mandatory legal markers (MIT, Apache, GPL-style obligations, notices, headers).
- **Scan-first, review-gated writes**: especially for **Melt**, no destructive edits until a human approves manifests and legal classifications.
- **Cosmetic cleanup ≠ portfolio value**: **Polish** explicitly scores whether changes are meaningful (features, abstractions, architecture) versus rename-only surface work.
- **Evidence-based reporting**: inventories and manifests cite paths, symbols, and configs; unknowns are labeled instead of guessed.

The narrative **Melt → Recast → Polish** comes from the design documents in `context/` (three-act forge: strip identity, define meaning, ship quality).

---

## Repository layout

| Path | Role |
|------|------|
| [`00_clean-up-md/SKILL.md`](00_clean-up-md/SKILL.md) | **Clean-up**: generalize tone in long-form markdown (context files, specs, skill bases) for shared reuse—read whole file, preserve structure and code fences. |
| [`new-repo-skills/01_codebase-inventory/SKILL.md`](new-repo-skills/01_codebase-inventory/SKILL.md) | **Codebase inventory**: non-destructive deep scan; produces inventory reports and optional machine-readable state. **Does not modify files.** |
| [`new-repo-skills/02_forge-melt/SKILL.md`](new-repo-skills/02_forge-melt/SKILL.md) | **Forge Melt**: legal/attribution audit, branding cleanup plan, rename/removal manifests—**scan-first, review-gated** before writes. |
| [`new-repo-skills/03_forge-recast/SKILL.md`](new-repo-skills/03_forge-recast/SKILL.md) | **Forge Recast**: README and technical docs **from the current code** and approved Melt artifacts; code-grounded, not marketing copy. |
| [`new-repo-skills/04_forge-polish/SKILL.md`](new-repo-skills/04_forge-polish/SKILL.md) | **Forge Polish**: final publication gate—legal, hygiene, technical quality, documentation accuracy, and **transformation quality rubric** (0–5 scores). |
| [`context/`](context/) | **Design archive**: original prompt plus synthesized answers (GPT-oriented and Claude-oriented copies and a merged `context-copy.md`) that motivated the skill split and handoffs. |

There is **no** `package.json` or application runtime in this repo; it is **skills + context** only.

---

## Recommended workflow order

```text
[Optional] codebase-inventory  →  forge-melt  →  forge-recast  →  forge-polish
```

1. **Codebase inventory** — Run when the target repository is unfamiliar or large. Delivers structure, tech stack, entry points, naming/branding traces, and risk signals **without** changing anything.
2. **Forge Melt** — Legal and notice audit first (hard gate), then manifests for renames and removals. Human approval before applying changes.
3. **Forge Recast** — After Melt outputs exist and are reviewed: regenerate `README.md`, `ARCHITECTURE.md`, and related docs; produce `DOCS_REVIEW.md`.
4. **Forge Polish** — Reconcile manifest, docs, and tree; emit checklist, remediation, `.publish-readiness.json`, and a verdict: `ready`, `ready-with-caveats`, or `not-ready`.

**Clean-up** is orthogonal: use it when a **markdown context or spec** (any filename) should be neutralized for reuse—not tied to a single reader’s chat tone.

---

## Typical artifacts by phase

These names come from the skill definitions; actual creation depends on the agent run and user approval.

### Inventory (`codebase-inventory`)

- `CODEBASE_INVENTORY.md` — primary report (template is specified in the skill).
- `.inventory-state.json` — optional structured extraction.
- `INVENTORY_RISKS.md` — optional for large or ambiguous repos.

### Melt (`forge-melt`)

- `LICENSE_AUDIT.md` — classifications (`must-preserve`, `must-update`, `may-relocate`, `manual-review`).
- `.refactor-manifest.json`, `.refactor-summary.md`, `.refactor-state.json`
- Optional: `.rename-map.json`, `.removal-log.md`, `.risk-register.md`

### Recast (`forge-recast`)

- `README.md`, `ARCHITECTURE.md`, `DOCS_REVIEW.md`
- Optional: `API.md`, `USAGE.md`, `DECISIONS.md`, `ROADMAP.md`, `.docs-coverage.json`

### Polish (`forge-polish`)

- `PORTFOLIO_READY_CHECKLIST.md`, `REMEDIATION_SUGGESTIONS.md`, `.publish-readiness.json`

---

## Using these skills in practice

1. **Point an agent at the skill path** — Load `SKILL.md` under each folder according to your tool’s skill format (frontmatter `name` / `description` is included for discovery).
2. **Pass explicit inputs** — Repository root, scan depth (`quick` / `standard` / `thorough` for inventory), publication goal (internal vs portfolio vs OSS), and scope (full repo vs selected packages).
3. **Respect review gates** — Do not treat manifest-approved renames or removals as automatic; the skills assume **human** sign-off on legal items, public API renames, and final narrative tone.

The design notes in `context/context-copy.md` also sketch an aspirational **CLI-style** baseline (`forge init`, `forge recast`, `forge polish`, `forge status`); this repository implements the **skill** layer, not that executable.

---

## Context folder

The files under `context/` preserve the **original design prompt** and **multi-model answers** that converged on:

- A **mandatory license gate** in the first transformation phase.
- Explicit **handoffs** (manifest → docs → readiness).
- **Measurable** transformation quality in the final phase.

They are reference material for **why** the skills are shaped as they are; operational truth lives in each `SKILL.md`.

---

## Scope and ethics

These skills assume **legitimate** reuse and refactoring: preserving attribution and license obligations where required, flagging ambiguous provenance, and avoiding instructions that erase third-party rights. They are not intended to disguise copied work as wholly original.

---

## Contributing

Edits should keep each `SKILL.md` self-contained: clear triggers, non-goals, workflows, outputs, quality bars, and failure/escalation conditions—matching the style of the existing files.

---

## License

This repository does not currently include a `LICENSE` file. Add one if the bundle is published or redistributed; skill text may be treated as documentation you wish to license explicitly.
