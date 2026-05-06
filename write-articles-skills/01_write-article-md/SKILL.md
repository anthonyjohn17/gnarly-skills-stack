---
name: write-article-md
description: Transform a source Markdown context document into a polished, publication-ready article. Use when converting context.md, notes, transcripts, or structured source Markdown into article.md while preserving structure, coherence, and source fidelity.
---

# Write Article Markdown

## Purpose

Turn a source Markdown document into a clear, publication-ready article without adding unsupported information. Preserve the source's core structure, argument flow, and technical claims while improving tone, formatting, and readability.

## When To Use

Use this skill when asked to:

- Convert `context.md` into `article.md`
- Turn transcript notes or structured Markdown into an article
- Polish source Markdown for publication
- Remove second-person language from an article draft
- Preserve source structure while improving prose

## Workflow

1. Read the entire source Markdown file before writing.
2. Identify the source structure: title, major sections, subsections, lists, tables, quotes, and code fences.
3. Rewrite the content as a coherent article while preserving the original order and meaning.
4. Remove chat framing, emojis, hype, and second-person language unless it appears in a quoted example that must remain verbatim.
5. Use proper Markdown formatting:
   - One clear `#` title
   - `##` and `###` headings for structure
   - Bullets for parallel lists
   - Tables only when comparison is clearer in tabular form
   - Fenced code blocks for literal examples
6. Keep claims faithful to the source. Do not add facts, examples, or conclusions not supported by the source.
7. If requested, remove numeric prefixes from section headings while keeping section order unchanged.
8. Write the finished article to the requested destination file.

## Style Rules

- Use a neutral, publication-ready voice.
- Prefer third-person or generalized phrasing.
- Avoid `you`, `your`, `we`, `I`, and `let's`.
- Replace direct-address phrasing with general subjects such as "the workflow," "the agent," "teams," "developers," or "practitioners."
- Keep the article clear and comprehensive, but do not inflate the source with unsupported material.
- Preserve important source concepts, definitions, takeaways, and mental models.

## Quality Check

Before finishing:

- Confirm the full source was read.
- Search the output for remaining second-person or chat phrasing.
- Verify headings still match their sections.
- Verify code fences, quotes, and tables are valid Markdown.
- Ensure the article preserves source coherence without adding unsupported claims.
