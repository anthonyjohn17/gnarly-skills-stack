# 7 Claude Code Mistakes — Detailed Reference

## 1. Running everything in one long session

Context fills up, earlier instructions get buried, output quality degrades measurably.

```
Bad:  Feature -> bug fix -> tests -> PR review -> refactor (all one session, 95% context)
Good: Feature -> /clear -> Bug fix -> /clear -> Tests -> /clear
```

Fix: `/clear` between every distinct task.

## 2. Writing vague prompts

Three things every prompt needs: what's broken, where it is, what "done" looks like.

```
Vague: "Fix the auth bug"
Specific: "The login endpoint at /api/auth/login returns 500 when the email
contains a plus sign. The error is in src/auth/validate.ts. Fix the regex
validation and add a test case for emails with plus signs."
```

Test: "Could Claude do this in one pass without a follow-up question?"

## 3. No feedback loop

Without verification, Claude writes code and says "done" with bugs still present. 2-3x quality improvement when feedback loops are added (per Boris Cherny, Claude Code creator).

```
Without: "Implement the shipping calculator" -> Claude writes code -> "Done!" -> 3 bugs in review
With: "Implement the shipping calculator. Run npm test after changes. Fix failures before finishing."
```

Best practice: Put the test command in CLAUDE.md so it's automatic every session.

## 4. No CLAUDE.md

Rules you repeat every session belong in CLAUDE.md. It loads automatically before your first prompt.

```markdown
# Stack
Next.js 14, TypeScript, Prisma ORM, Tailwind CSS

# Rules
- Functional components with hooks, no class components
- All API responses use {data, error, meta} format
- All database queries through Prisma, never raw SQL

# After every change
Run `npm run test` and fix failures before finishing
Run `npm run lint` and fix issues before finishing
```

## 5. Editing main branch directly

Worktrees give Claude an isolated copy. If it goes wrong, delete the worktree — main was never touched.

```
Risky:  claude "refactor the auth module" (works directly on your branch)
Safe:   claude -w "refactor-auth" (isolated worktree)
```

Use for: any task touching more than 2-3 files, refactors, features, anything uncertain.

## 6. Clicking yes on every permission

Either configure scoped permissions or use auto mode with the AI safety classifier.

```
Slow: Clicking yes 47 times per session
Fast: claude --permission-mode auto
```

Or scope permanently in `.claude/settings.json` with `allowedTools`.

## 7. One task at a time

Independent tasks can run in parallel, each in its own worktree.

```
Sequential: Feature A (30m) -> Feature B (30m) -> Feature C (30m) = 90+ min
Parallel:   claude -w feature-a --background
            claude -w feature-b --background
            claude -w feature-c --background
            = 30 min + review time
```

Use for: 3-4 independent features, not simple one-file changes.
