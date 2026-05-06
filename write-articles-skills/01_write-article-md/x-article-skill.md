---
name: x-article-md
description: Rewrite a source Markdown context document into a compact, modern X-style article while preserving the full argument, structure, ideas, and source fidelity. Use when creating x-article.md, short-form article drafts, or dense publication-ready Markdown from context.md.
---

# X Article Markdown

## Purpose

Transform a long source Markdown document into a tighter, more modern article format. The result should use fewer words than a full-length article while still preserving the source's complete argument, section flow, core ideas, and technical claims.

## When To Use

Use this skill when asked to:

- Create `x-article.md` from `context.md`
- Rewrite a long Markdown source into a compact article
- Make an article feel more modern, direct, and readable
- Preserve all source ideas while reducing word count
- Produce a shorter article suitable for fast reading or social publication

## Core Rule

Compact does not mean incomplete.

The rewrite should reduce repetition, soften verbose phrasing, and modernize pacing, but it must not remove source concepts, change the argument, or add unsupported claims.

## Workflow

1. Read the entire source Markdown file before writing.
2. Map the source into its major arcs, sections, claims, lists, tables, quotes, and code fences.
3. Preserve the original order of ideas unless the user explicitly asks for restructuring.
4. Rewrite each section in shorter prose:
   - Prefer direct sentences.
   - Remove filler and chat framing.
   - Merge repetitive points.
   - Keep definitions, takeaways, and mental models.
5. Use modern Markdown structure:
   - One clear `#` title
   - Short `##` headings without numeric prefixes unless requested
   - Compact paragraphs
   - Bullets for grouped ideas
   - Tables for direct comparisons
   - Fenced code blocks for literal examples
6. Remove emojis, hype, and second-person language unless preserved inside a required quote or example.
7. Keep every important source idea represented in the output.
8. Write the finished article to the requested destination, commonly `x-article.md`.

## Style Rules

- Use a concise, confident, publication-ready voice.
- Prefer short paragraphs over long exposition.
- Make transitions clear but minimal.
- Avoid `you`, `your`, `we`, `I`, and `let's`.
- Replace direct address with generalized phrasing such as "developers," "teams," "agents," "models," "the workflow," or "the system."
- Preserve punchy source claims as quotes when useful.
- Do not introduce new examples, facts, technologies, or conclusions not found in the source.

## Compression Guidelines

Keep:

- Main thesis
- Section sequence
- Key definitions
- Comparisons
- Lists of benefits, risks, and takeaways
- Mental models
- Final verdicts or bottom lines

Cut or compress:

- Chatty setup lines
- Repeated framing
- Decorative language
- Redundant explanations
- Overly long transitions
- Numbering in headings, unless requested

## Output Shape

Aim for a compact article that still feels complete:

```markdown
# [Short, Strong Title]

[Brief opening that states the thesis and stakes.]

## [Major Section]

[Short paragraphs and focused bullets.]

## [Next Major Section]

[Continue preserving the original flow.]

## Final Verdict

[Clear conclusion faithful to the source.]
```

## Quality Check

Before finishing:

- Confirm the full source was read.
- Confirm every major source section has a corresponding article section or compressed equivalent.
- Search for remaining second-person or chat phrasing.
- Verify the article is shorter and tighter than the full article version.
- Verify Markdown headings, tables, quotes, and code fences are valid.
- Ensure no unsupported claims were added.
