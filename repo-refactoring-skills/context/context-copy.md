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

# GPT:

This response defines the work as a three-phase transformation pipeline and places licensing obligations at the front of the process.

For open-source inputs, attribution cannot be removed when license terms require preservation (for example, MIT/Apache/GPL conditions). The practical objective is to:

- remove branding/marketing noise
- refactor naming and structure
- layer original engineering decisions and features
- preserve and document lineage where required

The framing is renovation rather than erasure: modernize and re-author the system while preserving mandatory legal markers.

---

# 🧭 Core Objective

The objective is a **repeatable system** that:

1. **Normalizes and de-noises a repo**
2. **Reinterprets and documents it as an original system**
3. **Polishes it into a deployable, portfolio-grade artifact**

Across:

- 10–15 repos
- Mixed sizes (small → monorepos)
- Mixed origins (internal code + external code)

This calls for **3 modular skills (pipelines)** that can run sequentially or independently.

---

# 🧩 The Three Core Skills (Refined)

## 1. 🧹 Codebase Sanitization & Identity Reset

This is the **strip-to-structure phase**.

### 🎯 Purpose

Turn a noisy, identity-heavy repository into a **neutral, analyzable system**.

### ⚙️ What This Skill Actually Does

#### A. Remove Surface-Level Noise

- README marketing fluff
- Badges, sponsorship links
- Demo links irrelevant to the refactored version
- Old screenshots/videos

#### B. Normalize Naming (Carefully)

- Rename:
  - Repo name
  - Package/module names
  - Key domain concepts (if needed)
- Avoid blind renaming:
  - Avoid renaming symbols that are not yet fully understood
  - Preserve semantic meaning

#### C. Strip Non-Essential Files

- `.github/` workflows (unless useful)
- Old CI/CD configs
- Legacy docs
- Unused scripts

#### D. Detect Dead Code

- Unused imports
- Unused functions/classes
- Orphaned modules

#### E. License Awareness ⚠️

- Keep original license and notices when required
- Add:
  - `NOTICE` file if needed
  - Attribution section later in README

---

### 🧠 How to Make This Skill Effective

Use a **repeatable checklist + semi-automated tooling**:

**Inputs**

- Repo path
- Language(s)
- Desired project name

**Outputs**

- Cleaned repo
- Rename map (old → new)
- Removal log (what was stripped)

---

### 🔁 When to Run It

- **Immediately after cloning**
- Before any deep refactoring
- Before understanding architecture (yes, really)

Why?
Because noise distorts architectural understanding.

---

## 2. 📜 Spec Reconstruction & README Rewriting

This phase establishes **technical authorship and direction**.

### 🎯 Purpose

Reframe the project as:

> “This is what this system is and where it is going.”

---

### ⚙️ What This Skill Does

#### A. Reverse Engineer the System

- What problem does it solve?
- What are the core modules?
- What’s the data flow?

#### B. Define Your Version of the Project

- Rename the concept if needed
- Reposition it:
  - Tool → Platform
  - Script → Framework
  - Demo → Production-ready system

#### C. Write a New README

Structure:

```md
# Project Name

## Overview
What this system does (current framing)

## Architecture
High-level components

## Features
What it supports (actual, not aspirational)

## Setup
How to run it

## Usage
Examples

## Roadmap
Planned additions

## Attribution (if required)
Original sources
```

---

#### D. Create a Spec Layer (Optional but Powerful)

- `docs/architecture.md`
- `docs/design-decisions.md`
- `docs/roadmap.md`

This often separates:

> hobby repo -> serious engineering artifact

---

### 🧠 What Makes This Skill Strong

This is not summarization; it is **technical re-authoring**.

Decisions should make explicit:

- what is core vs. incidental
- what is stable vs. evolving
- what direction the system will take

---

### 🔁 When to Run It

- After initial cleanup
- After light code exploration
- Before heavy refactoring

---

## 3. 🧪 Production Polish & Deployment Readiness

This is the **publish/no-publish gate**.

### 🎯 Purpose

Ensure the project is:

- intentional
- stable
- portfolio-ready

---

### ⚙️ What This Skill Does

#### A. Structural Integrity Checks

- Clear folder structure
- No random scripts lying around
- Consistent naming conventions

#### B. Code Quality

- Linting
- Formatting
- Type safety (if applicable)
- Error handling

#### C. Runtime Validation

- Does it actually run?
- Does the main feature work?

#### D. Dev Experience

- One-command setup (or close)
- Clear instructions

#### E. Portfolio Signal Boost

- Clean README
- Screenshots or demo
- Defined use case

---

### ✅ Ready-to-Publish Checklist

- Project runs locally
- README is clear and complete
- No obvious dead code
- Naming is consistent
- Attribution handled correctly
- Repo structure is clean
- Core feature works reliably

---

### 🔁 When to Run It

- After refactoring
- Before pushing to GitHub
- Before sharing publicly

---

# 🧠 Operating Model (How They Work Together)

Use a **3-act transformation**:

### Act I — Strip

> remove noise, expose structure
> 👉 Skill 1

### Act II — Interpret

> define meaning, rewrite narrative
> 👉 Skill 2

### Act III — Refine

> make it shippable and dependable
> 👉 Skill 3

---

# ⚙️ Turning This Into a Repeatable System

Formalize this into:

### 🧰 A CLI Tool or Script Pipeline

```bash
refactor-repo init <repo>
refactor-repo clean
refactor-repo spec
refactor-repo polish
```

---

### 🧠 Or Prompt-Based AI Skills

Each skill becomes a reusable instruction set:

#### Skill 1 Prompt

> “Scan this repo and identify:
>
> - branding/marketing content
> - unused code
> - inconsistent naming
> Return a cleanup plan + rename map.”

#### Skill 2 Prompt

> “Analyze this codebase and generate:
>
> - system overview
> - architecture breakdown
> - rewritten README”

#### Skill 3 Prompt

> “Evaluate this repo for production readiness:
>
> - structure
> - code quality
> - usability
> Return a checklist + fixes.”

---

# ⚠️ Strategic Constraint (Important)

If the goal is:

> “Make it look like a completely new project”

avoid:

- shallow renaming
- cosmetic changes

because technical reviewers can detect shallow changes quickly.

Instead, target:

> **conceptual transformation**

That includes:

- new features
- new abstractions
- new architecture decisions

That’s what truly makes it yours.

---

# 🧩 Final Mental Model

This workflow is not code copying; it is a **three-phase forge**:

- 🔥 Melt (strip identity)
- 🧠 Recast (define meaning)
- 🛠️ Polish (ship quality)

Applied repeatedly, this process yields consistent engineering standards across repositories.

---

## Answer 2 (Claude):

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