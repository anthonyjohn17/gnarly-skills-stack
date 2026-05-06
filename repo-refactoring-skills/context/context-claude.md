# CONTEXT

# Prompt:

Design a three-skill system to refactor and redesign repositories sourced from both open-source projects and internally created projects.

The system must support 10-15 repositories of mixed sizes (small projects through monorepos) and should prepare each repository for high-quality public publication (for example, GitHub portfolio use).

The target skills are:

1. **Codebase cleanup and identity normalization**
  Scan the repository, remove non-essential marketing content/legacy branding, normalize naming where appropriate, and produce a controlled change plan.
2. **Documentation and specification reconstruction**
  Generate a fresh README and supporting specs that accurately describe the refactored system.
3. **Final polish and release readiness validation**
  Run structured checks to confirm code quality, project clarity, and publication readiness.

Provide a detailed, practical operating model for these three skills:

- clear objective and scenario framing
- exact role of each skill
- execution order and rerun strategy
- outputs/artifacts per phase
- review gates and risk controls
- guidance that works across languages, architectures, and repository scales

Also account for licensing and attribution obligations where legally required.

---

## Claude:

This response defines a systematic three-skill architecture designed for consistent operation across 10-15 repositories with varied size, language, and structure.

## Objective & Scenario

**Goal**: Programmatically prepare open-source and prior internal projects for portfolio-grade publication.

**Constraints & Context**:

- **Scale**: 10-15 repositories of varying sizes (small scripts to monorepos)
- **Diversity**: Different languages (JavaScript, Python, etc.), architectures (monorepo vs. single package), project types (tools, libraries, templates)
- **Philosophy**: semi-autonomous workflow with mandatory human review gates between skills
- **Output**: production-ready code + documentation ready for commit
- **Non-Goal**: bypassing licensing obligations; this model assumes legitimate reuse/refactoring with legal constraints preserved

---

## Three-Skill Architecture

### **Skill 1: Codebase Inventory & Attribution Removal**

**Purpose**: deep-scan repositories to understand structure, identify and replace non-essential branding, and suggest safe renames

**When to run**: first, before any other processing.

**Key design principles**:

- **Non-destructive scanning first** — never modify files, only report
- **Context-aware** — understand the project type (Node lib, Python tool, React app, monorepo) before suggesting changes
- **Generates a refactoring manifest** — a detailed JSON/YAML report showing:
  - All instances of previous creator/project name
  - Suggested variable/function renames (with confidence levels)
  - Marketing language/boilerplate flagged for removal
  - Project structure + entry points identified
- **Human review gate** — a reviewer must approve the manifest before any writes
- **Idempotent operations** — tracks which changes have been applied

**Inputs needed**:

- Path to repo root
- Project type hint (optional; skill can auto-detect)
- Scope (e.g., "remove all references to 'OldProjectName'", "rename all variables like `oldPrefix_`*")

**Output**:

- `.refactor-manifest.json` — detailed change log with before/after examples
- `.refactor-changes-applied.log` — what was actually changed (created after user approval)
- A human-readable summary report

---

### **Skill 2: Dynamic README & Spec Generation**

**Purpose**: analyze the refactored codebase and write fresh, accurate documentation

**When to run**: After Skill 1 is complete and approved (uses refactored code as input)

**Key design principles**:

- **Code-driven documentation** — reads actual source to generate accurate specs (not guessing)
- **Project-type aware** — different templates for libs vs. tools vs. apps vs. monorepos
- **Discovers intent from code** — analyzes entry points, exports, public APIs to understand what the project *does*
- **Captures architecture** — directory structure, module relationships, data flow
- **Generates multiple formats**:
  - `README.md` — user-friendly intro + quick start
  - `ARCHITECTURE.md` — internal structure & design decisions
  - `API.md` or `DOCS.md` — detailed API/usage docs (language-dependent)
- **Preserves functional accuracy** — focuses on what the code does, not who authored it

**Inputs needed**:

- Path to refactored repo
- Refactoring manifest from Skill 1 (to understand what changed)
- Desired documentation scope (e.g., "comprehensive" vs. "minimal")
- Target audience hint (developers, end-users, both)

**Output**:

- `README.md` — ready to commit
- `ARCHITECTURE.md` — optional, for complex projects
- `API.md` / language-specific docs
- Metadata report (coverage percentage, detected APIs, etc.)

---

### **Skill 3: Portfolio-Readiness Checklist & Validation**

**Purpose**: verify publication readiness, catch unresolved attribution issues, and validate code quality

**When to run**: After Skill 2 is complete (final gate before GitHub commit)

**Key design principles**:

- **Multi-layer validation**:
  - **Attribution check** — searches for remaining creator/old project names in code + docs
  - **Codebase hygiene** — detects console.logs, TODOs, dead code, missing tests
  - **Documentation completeness** — verifies READMEs, license clarity, setup instructions
  - **Code quality** — linting, type safety (if applicable), dependency security
  - **Portfolio viability** — asks: "Is this project *interesting* to showcase?"
- **Generates a deployment checklist** — itemized pass/fail report with remediation suggestions
- **Before/after comparison** — shows what Skill 1 changed vs. what Skill 2 generated
- **Flags for manual review** — edge cases where human judgment is needed

**Inputs needed**:

- Path to refactored repo
- Refactoring manifest from Skill 1
- README/docs from Skill 2
- Quality thresholds (strictness level)

**Output**:

- `PORTFOLIO_READY_CHECKLIST.md` — itemized pass/fail report
- `REMEDIATION_SUGGESTIONS.md` — what to fix before commit
- Final readiness score (0-100%)

---

## Workflow & Sequencing

```
[Repo Input] 
    ↓
[Skill 1: Inventory & Attribution Removal]
    ├─ Scan codebase (non-destructive)
    ├─ Generate manifest
    └─ 🚪 HUMAN REVIEW GATE (approve changes)
    ↓
[Auto: Apply approved changes]
    ↓
[Skill 2: README & Spec Generation]
    ├─ Analyze refactored code
    ├─ Generate docs
    └─ 🚪 HUMAN REVIEW GATE (verify accuracy/tone)
    ↓
[Skill 3: Portfolio-Readiness Validation]
    ├─ Run checklist
    ├─ Flag issues
    └─ 🚪 FINAL GATE (ready for GitHub commit?)
    ↓
[Commit to GitHub]
```

---

## Critical Design Patterns for These Skills

### **1. Codebase-Type Auto-Detection**

Each skill must identify:

- **Language(s)** — JavaScript, Python, Go, etc.
- **Architecture** — monorepo (Lerna, Yarn workspaces, Turborepo) vs. single package
- **Framework** — React, Vue, Django, Flask, etc. (impacts documentation style)
- **Size** — small script vs. large enterprise project (changes processing strategy)

This changes how each skill operates. Example:

- A React monorepo needs different variable-renaming logic than a Python CLI tool
- A monorepo needs Skill 1 to handle interdependencies between packages

### **2. State Management Across Skills**

Each skill should:

- **Read outputs from previous skills** (manifest → docs → checklist)
- **Never overwrite** user-edited files
- **Track applied changes** in a `.refactor-state.json` file
- **Allow re-runs** without breaking previous work

### **3. Large Codebase Handling**

For 10-15 repos and monorepos:

- **Chunk processing** — don't load entire repos into context at once; scan incrementally
- **Streaming reports** — write findings to files as we go (not all in memory)
- **Selective scanning** — skip node_modules, .git, build artifacts automatically
- **Dependency mapping** — understand monorepo relationships to avoid breaking renames

### **4. Language & Framework Flexibility**

- **Skill 1**: Use generic AST/regex patterns + language-specific refactoring tools (e.g., for JavaScript, could use AST via Node; for Python, use ast module)
- **Skill 2**: Template system that adapts docs based on detected language/framework
- **Skill 3**: Quality checks adapt to language (e.g., ESLint for JS, Pylint for Python)

### **5. Human Review Gates**

Each skill should:

- **Export human-readable summaries** (markdown, not JSON)
- **Highlight risky changes** (e.g., "renaming `getUserId()` to `getId()` appears 47 times")
- **Provide a simple approval mechanism** (YAML file user edits, or structured prompts)

---

## Implementation Strategy

Recommended implementation: **three separate skill files** that:

1. Accept a repo path as primary input
2. Output structured reports (JSON manifests + markdown summaries)
3. Can be chained together via stored state files
4. Use model-assisted analysis where needed (especially for Skill 2 documentation synthesis).

---

## Answer 3:

## Comparative Assessment (Essential)

Both responses are useful but optimized for different outcomes:

- **Response 1 strength**: framing clarity, legal-attribution emphasis, and strategic warning against cosmetic-only transformations.
- **Response 2 strength**: implementation depth, explicit skill interfaces, state handling, and review-gated workflow design.

### Essential synthesis for the base context

1. Keep the three-phase model (`Melt -> Recast -> Polish`) for clear mental structure.
2. Make license/notice audit a mandatory hard gate in Skill 1.
3. Preserve explicit handoffs between skills (manifest -> docs -> readiness report).
4. Enforce human review gates before writes and before final publication.
5. Evaluate transformation quality in Skill 3 using measurable criteria (feature originality, abstraction changes, architectural differentiation).

### Minimal operating baseline

```text
forge init <repo>     # Melt: audit, cleanup plan, manifest
forge recast <repo>   # Recast: README/spec regeneration
forge polish <repo>   # Polish: readiness checks + score
forge status <repo>   # Pipeline state
```

Use this integrated baseline as the foundation for building all three skills with consistency across repository types and scales.