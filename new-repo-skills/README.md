# New repo skills — forge pipeline stages

Sequential **Agent Skill** stubs for scaffolding and hardening **new repositories**: inventory the codebase, then apply the **forge** narrative (**melt → recast → polish**) as staged skill folders (`01_*` … `04_*`). These are prompts and procedural guidance for AI-assisted refactors—not a turnkey CLI unless you wire them yourself.

> **Portfolio:** Part of **[gnarly-skills-stack](https://github.com/anthonyjohn17/gnarly-skills-stack)** — **[John Anthony (@anthonyjohn17)](https://github.com/anthonyjohn17)**. Use together with **`repo-refactoring-skills/`** (design context) and **`write-articles-skills/`** (long-form collateral) where applicable.

## Layout

| Folder | Purpose |
|--------|---------|
| `01_codebase-inventory/` | Understand structure, dependencies, and publication risks before rewriting. |
| `02_forge-melt/` | Strip conflicting identity/noise subject to legal and license constraints. |
| `03_forge-recast/` | Re-anchor documentation and naming on what the system actually does. |
| `04_forge-polish/` | Publication-quality pass: consistency, README quality, reviewer-facing clarity. |

Copy or symlink folders into `.claude/skills/`, `.cursor/skills/`, or your assistant’s configured skills root.
