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

