# Agent Skills (subtree)

Part of **[gnarly-skills-stack](../README.md)** — portfolio subtree curated by **[John Anthony (@anthonyjohn17)](https://github.com/anthonyjohn17)**.

TypeScript monorepo for installing and managing a **catalog of agent skills** (packaged `SKILL.md` trees) across multiple coding agents. Upstream: [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills).

| Item | Notes |
|------|--------|
| npm | `@tech-leads-club/agent-skills` |
| Docs site | [tech-leads-club.github.io/agent-skills](https://tech-leads-club.github.io/agent-skills/) |
| Node | 22+ (see package constraints in repo) |

**Security:** Review skills before use. The upstream project documents CLI safeguards, lockfiles, scanning, and reporting in [`SECURITY.md`](SECURITY.md) at the subtree root. Third-party skills remain **untrusted** until you audit them.

## Table of contents

- [What are skills?](#what-are-skills)
- [Security & trust](#security--trust)
- [Supported agents](#supported-agents)
- [Featured skills](#featured-skills)
- [Quick start](#quick-start)
- [How it works](#how-it-works)
- [MCP server](#mcp-server)
- [Contributing](#contributing)
- [Content & authorship](#content--authorship)
- [License and attribution](#license-and-attribution)

## What are skills?

Skills are packaged instructions and resources that extend AI agents. Each skill is typically a directory with `SKILL.md`, optional `templates/`, and optional `references/`.

```
packages/skills-catalog/skills/
  (category-name)/
    skill/
      SKILL.md          ← Main instructions
      templates/        ← File templates
      references/       ← On-demand documentation
```

## Security & trust

The CLI implements path sanitization, lockfile handling, optional scanning with [Snyk Agent Scan](https://github.com/snyk/agent-scan), and related controls described in [SECURITY.md](SECURITY.md). Scan results and allowlists are not a substitute for your own review of skill content.

## Supported agents

Install skills to any of these AI coding agents:

<div align="center">
<br />

|                     Tier 1 (Popular)                      |                            Tier 2 (Rising)                             |                   Tier 3 (Enterprise)                   |
| :-------------------------------------------------------: | :--------------------------------------------------------------------: | :-----------------------------------------------------: |
|         **[Claude Code](https://claude.ai/code)**         |                    **[Aider](https://aider.chat)**                     |   **[Amazon Q](https://aws.amazon.com/q/developer/)**   |
|        **[Cline](https://github.com/cline/cline)**        |               **[Antigravity](https://idx.google.com)**                |       **[Augment](https://www.augmentcode.com)**        |
|             **[Cursor](https://cursor.com)**              | **[Gemini CLI](https://ai.google.dev/gemini-api/docs/code-execution)** |    **[Droid (Factory.ai)](https://www.factory.ai)**     |
| **[GitHub Copilot](https://github.com/features/copilot)** |                  **[Kilo Code](https://kilocode.ai)**                  | **[OpenCode](https://github.com/opencode-ai/opencode)** |
|       **[Windsurf](https://codeium.com/windsurf)**        |                     **[Kiro](https://kiro.dev/)**                      |  **[Sourcegraph Cody](https://sourcegraph.com/cody)**   |
|                                                           |    **[OpenAI Codex](https://openai.com/index/introducing-codex/)**     |         **[Tabnine](https://www.tabnine.com)**          |
|                                                           |                    **[Roo Code](https://roo.dev)**                     |                                                         |
|                                                           |                    **[TRAE](https://docs.trae.ai)**                    |                                                         |

</div>

<p align="center">
  <sub>Request additional agent targets via upstream <a href="https://github.com/tech-leads-club/agent-skills/issues/new">issues</a>.</sub>
</p>

## Featured skills

A glimpse of what's available in our growing catalog:

| Skill                                                                                              | Category    | Description                                                                                                                                                                        |
| -------------------------------------------------------------------------------------------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[tlc-spec-driven](<packages/skills-catalog/skills/(development)/tlc-spec-driven>)**              | Development | Project and feature planning with 4 phases: Specify → Design → Tasks → Implement. Creates atomic tasks with verification criteria and maintains persistent memory across sessions. |
| **[aws-advisor](<packages/skills-catalog/skills/(cloud)/aws-advisor>)**                            | Cloud       | Expert AWS Cloud Advisor for architecture design, security review, and implementation guidance. Leverages AWS MCP tools for documentation-backed answers.                          |
| **[playwright-skill](<packages/skills-catalog/skills/(web-automation)/playwright-skill>)**         | Automation  | Complete browser automation with Playwright. Test pages, fill forms, take screenshots, validate UX, and automate any browser task.                                                 |
| **[figma](<packages/skills-catalog/skills/(design)/figma>)**                                       | Design      | Fetch design context from Figma and translate nodes into production code. Design-to-code implementation with MCP integration.                                                      |
| **[security-best-practices](<packages/skills-catalog/skills/(security)/security-best-practices>)** | Security    | Language and framework-specific security reviews. Detect vulnerabilities, generate reports, and suggest secure-by-default fixes.                                                   |

<p align="center">
  <a href="#-quick-start"><strong>→ Browse all skills</strong></a>
</p>

## Quick start

### Install Skills in Your Project

```bash
npx @tech-leads-club/agent-skills
```

This launches an interactive wizard:

1. **Choose Action** — "Install skills" or "Update installed skills"
2. **Browse & Select** — Filter by category or search
3. **Choose agents** — Pick target agents (Cursor, Claude Code, etc.)
4. **Installation method** — Copy (recommended) or Symlink
5. **Scope** — Global (user home) or Local (project only)

Each step shows a **← Back** option to return and revise your choices.

### CLI Options

> **Note**: You can use either `npx @tech-leads-club/agent-skills` or install globally and use `agent-skills` directly.

```bash
# Interactive mode (default)
npx @tech-leads-club/agent-skills
# or: agent-skills (if installed globally)

# List available skills
agent-skills list
agent-skills ls        # Alias

# Install one skill
agent-skills install -s tlc-spec-driven

# Install multiple skills at once
agent-skills install -s aws-advisor coding-guidelines docs-writer

# Install to specific agents
agent-skills install -s my-skill -a cursor claude-code

# Install multiple skills to multiple agents
agent-skills install -s aws-advisor nx-workspace -a cursor windsurf cline

# Install globally (to ~/.gemini, ~/.claude, etc.)
agent-skills install -s my-skill -g

# Use symlink instead of copy
agent-skills install -s my-skill --symlink

# Force re-download (bypass cache)
agent-skills install -s my-skill --force

# Update a specific skill
agent-skills update -s my-skill

# Update all installed skills
agent-skills update

# Remove one skill
agent-skills remove -s my-skill

# Remove multiple skills at once
agent-skills remove -s skill1 skill2 skill3
agent-skills rm -s my-skill    # Alias

# Remove from specific agents
agent-skills remove -s my-skill -a cursor windsurf

# Force removal (bypass lockfile check)
agent-skills remove -s my-skill --force

# Manage cache
agent-skills cache --clear           # Clear all cache
agent-skills cache --clear-registry  # Clear only registry
agent-skills cache --path            # Show cache location

# View audit log
agent-skills audit                   # Show recent operations
agent-skills audit -n 20             # Show last 20 entries
agent-skills audit --path            # Show audit log location

# Show contributors and credits
agent-skills credits

# Show help
agent-skills --help
```

### Global Installation (Optional)

```bash
npm install -g @tech-leads-club/agent-skills
agent-skills  # Use 'agent-skills' instead of 'npx @tech-leads-club/agent-skills'
```

## How it works

The CLI fetches skills **on-demand** from our CDN:

1. **Browse** — The CLI fetches the skills catalog (~45KB)
2. **Select** — You choose the skills you need
3. **Download** — Selected skills are downloaded and cached locally
4. **Install** — Skills are installed to your agent's configuration

### Caching

Downloaded skills are cached in `~/.cache/agent-skills/` for offline use.

```bash
# Clear the cache
rm -rf ~/.cache/agent-skills
```

## MCP server

`@tech-leads-club/agent-skills-mcp` is an MCP server that exposes the skills catalog directly to AI agents via **progressive disclosure** — search first, then fetch only what's needed.

| Tool                | Purpose                              |
| :------------------ | :----------------------------------- |
| `list_skills`       | Browse all skills by category        |
| `search_skills`     | Find skills by intent (fuzzy search) |
| `read_skill`        | Load a skill's main instructions     |
| `fetch_skill_files` | Fetch specific reference files       |

`list_skills` should be called only when the user explicitly asks to browse/list the catalog.

**Quick install** (works with any MCP-compatible client):

```json
{
  "mcpServers": {
    "agent-skills": {
      "command": "npx",
      "args": ["-y", "@tech-leads-club/agent-skills-mcp"]
    }
  }
}
```

→ Full setup for all clients (Cursor, Claude Code, VS Code, etc.), caching, and error reference: **[packages/mcp/README.md](packages/mcp/README.md)**

## Contributing

We welcome contributions! Please see our [CONTRIBUTING.md](CONTRIBUTING.md) file for detailed guidelines on how to set up your local environment, create new skills, contribute to the marketplace, and follow our release processes.

## Content & authorship

This subtree aggregates curated skills from multiple authors. For **issues with this checkout inside [gnarly-skills-stack](https://github.com/anthonyjohn17/gnarly-skills-stack)** (paths, symlinks, monorepo layout), open an issue **[here](https://github.com/anthonyjohn17/gnarly-skills-stack/issues)**. For **upstream catalog/engine** concerns, prefer **[Tech Leads Club issues](https://github.com/tech-leads-club/agent-skills/issues/new)** or the upstream contact paths.

## License and attribution

- **Software Engine:** The application source code (CLI, scripts, tools) is licensed under the **[MIT License](LICENSE)**.
- **Tech Leads Club Skills:** Unless otherwise stated, all skill files (`SKILL.md`) authored by the repository maintainers are licensed under the **[Creative Commons Attribution 4.0 International License (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/)**.
- **Third-Party Skills:** Some skills included in this catalog are created by the community or original authors. These skills retain their original licenses and copyrights. Please check the individual `SKILL.md` files for specific licensing and author attribution.

Upstream may require attribution for some catalog content; see `LICENSE` files and each skill’s frontmatter.
