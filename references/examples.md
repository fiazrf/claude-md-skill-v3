# Annotated Examples

---

## Example 1: Lean React + TypeScript Project (Good — Pure Architecture)

```markdown
<!-- Last reviewed: 2026-05. Owner: Rana. Re-audit at next major refactor. -->

# Acme Dashboard
React + TypeScript SaaS. State: Zustand. Backend: Supabase. Styling: Tailwind.

## Commands
- Dev: `npm run dev`
- Test single: `npm run test -- --grep "[name]"`
- Typecheck: `npm run typecheck`
- Supabase local: `supabase start`

## Architecture
- State: `/src/stores/` — never colocate in components; use Zustand stores
- API: `/src/lib/api/` — all Supabase calls go here; never call Supabase directly in components
- Types: `/src/types/` — shared types only; never define types inside component files

## Workflow
- Run typecheck after every edit session
- Write a unit test for every new utility in `/src/lib/`
- Branch naming: `feature/[ticket]-[short-desc]`

## Constraints
- IMPORTANT: Never commit to main; branch from develop
- IMPORTANT: Never use `any`; prefer `unknown` with type guards
- IMPORTANT: Never call Supabase outside `/src/lib/api/`; all queries go through `/src/lib/api/`

## Glossary
- Widget: reusable dashboard panel (`/src/components/widgets/`)
- Pipeline: multi-step data processing flow (`/src/pipeline/`)

## Reference Docs
- Full spec: `docs/spec.md`
- DB schema: `docs/schema.md`
- Design system: `docs/ui-system.md`
```

**Why this works:**
- ~30 lines, ~450 tokens
- Every rule is concrete and verifiable
- Every prohibition is paired with an alternative
- Constraints use IMPORTANT for the 3 truly critical rules; others plain
- Docs referenced as pointer text (not @-imports) so they don't load every session
- Maintainer comment at top (free tokens)

---

## Example 2: The Documentation Dump (Bad)

```markdown
# My Project

This project is a React application built using modern web development practices.
It uses TypeScript for type safety and follows component-based architecture.
The project was started in 2023 and has grown significantly since then.

[continues for 40 lines explaining the project's history, philosophy, and goals]

## Important Notes
- Try to use TypeScript when possible
- You should probably avoid using any type
- It's usually better to use const instead of let
- Generally prefer functional components

## Architecture
The src directory contains all source code. Inside src, there is a components
directory which holds React components. There is also a pages directory for
page-level components. The utils directory contains utility functions...

[continues for 30 more lines describing obvious folder structure]
```

**Why this fails:**
- ~80 lines explaining context Claude doesn't need to act correctly
- Every rule is hedged into ambiguity ("try to", "probably", "usually", "generally")
- Architecture section describes structure Claude can read for itself
- Zero IMPORTANT rules → no hard constraints surface
- Result: Claude treats nothing as binding

---

## Example 3: Lean CLAUDE.md With Behavioral Layer (Best for Most Projects)

The behavioral layer prevents the four most common, most expensive Claude Code failures — even when no project-specific rule was violated.

```markdown
<!-- Last reviewed: 2026-05. Owner: Dev team. -->

# Enrouter
SaaS dispatch OS for freight dispatchers.
Stack: React + TypeScript | Supabase | Tailwind | Zustand

## Commands
- Dev: `npm run dev`
- Typecheck: `npm run typecheck`
- Test: `npm run test:unit -- --watch`
- Supabase: `supabase start`

## Architecture
- State: `/src/stores/` (Zustand) — never colocate in components; always use Zustand stores
- API: `/src/lib/api/` — all Supabase calls go here; never call Supabase directly in components
- Types: `/src/types/` — shared types only; never define types inside component files

## Workflow
- Run typecheck after every edit session
- Branch naming: `feature/[id]-[desc]`

## Constraints
- IMPORTANT: Never commit to main; branch from develop
- IMPORTANT: Never use `any`; prefer `unknown` with type guards
- IMPORTANT: Never call Supabase outside `/src/lib/api/`; all queries go through `/src/lib/api/`
- IMPORTANT: Never hardcode carrier IDs or load IDs; use `/src/constants/`

## Behavior

**Before implementing:**
- State assumptions explicitly. If uncertain, ask — don't guess and run.
- If multiple interpretations exist, present them; don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.

**While implementing:**
- Minimum code that solves the problem. No unrequested features or abstractions.
- Touch only what the task requires. Don't improve adjacent code or formatting.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it — don't delete it.

**When verifying:**
- For multi-step tasks, state a plan with explicit verify steps before starting.
- Every changed line must trace directly to the user's request.

## Glossary
- Carrier Pipeline: 4-stage onboarding flow (`/src/pipeline/`)
- Load Board: real-time load matching view (`/src/pages/loads/`)
- Dispatch Card: single load assignment UI unit

## Reference Docs
- Full spec: `docs/enrouter-spec.md`
- DB schema: `docs/schema.md`
- Design system: `docs/ui-system.md`
```

**Why this works:**
- ~55 lines, ~750 tokens — still well under budget
- Project-specific constraints + behavioral guardrails in one file
- Behavioral section is short form — appropriate for most projects
- Covers all four Karpathy failure modes
- Every constraint is paired with an alternative
- Maintainer comment at top

---

## Example 4: Path-Scoped Architecture (Good — for Larger Projects)

### Root CLAUDE.md (~55 lines)

```markdown
<!-- Last reviewed: 2026-05. Owner: Dev team. -->

# Enrouter
SaaS dispatch OS. React + TypeScript | Supabase | Tailwind | Zustand

## Commands
- Dev: `npm run dev`
- Typecheck: `npm run typecheck`
- Test: `npm run test:unit -- --watch`
- Supabase: `supabase start`

## Workflow
- Run typecheck after every edit session
- Branch naming: `feature/[id]-[desc]`

## Constraints
- IMPORTANT: Never commit to main; branch from develop
- IMPORTANT: Never use `any`; prefer `unknown` with type guards
- IMPORTANT: Never call Supabase outside `/src/lib/api/`; all queries go through `/src/lib/api/`
- IMPORTANT: Never hardcode carrier IDs; use `/src/constants/`

## Behavior

**Before implementing:**
- State assumptions explicitly. If uncertain, ask — don't guess and run.
- If multiple interpretations exist, present them; don't pick silently.

**While implementing:**
- Minimum code that solves the problem. No unrequested features or abstractions.
- Touch only what the task requires. Don't improve adjacent code or formatting.
- Match existing style, even if you'd do it differently.

**When verifying:**
- For multi-step tasks, state a plan with explicit verify steps before starting.

## Glossary
- Carrier Pipeline: 4-stage onboarding flow (`/src/pipeline/`)
- Load Board: real-time load matching view (`/src/pages/loads/`)
- Dispatch Card: single load assignment UI unit

## Reference Docs
- Full spec: `docs/enrouter-spec.md`
- DB schema: `docs/schema.md`
- Design system: `docs/ui-system.md`
```

### .claude/rules/frontend.md

```markdown
---
paths:
  - "src/components/**/*.{ts,tsx}"
  - "src/pages/**/*.tsx"
---

# Frontend Rules

- Use functional components with hooks; never class components
- Styling: Tailwind classes only; never inline styles
- Animation: Motion library; never CSS transitions
- Aesthetic: dark command-center — see `docs/ui-system.md` for design tokens
```

### .claude/rules/database.md

```markdown
---
paths:
  - "supabase/**"
  - "src/lib/api/**"
  - "migrations/**"
---

# Database Rules

- All queries via `/src/lib/api/`; never query Supabase directly in components
- IMPORTANT: Every new table requires an RLS policy — see `docs/schema.md`
- Never use `select(*)`; always specify columns
- Migrations: forward-only; never edit applied migrations
```

### .claude/rules/testing.md

```markdown
---
paths:
  - "**/*.test.ts"
  - "**/*.test.tsx"
  - "**/*.spec.ts"
---

# Testing Rules

- Unit tests use Vitest; integration uses Playwright
- Mock Supabase via `/src/test/mocks/supabase.ts`
- Every utility function in `/src/lib/` requires a test
```

**Per-session token cost breakdown:**
- Editing a component: root CLAUDE.md + frontend.md loaded = ~75 lines
- Editing a migration: root CLAUDE.md + database.md loaded = ~70 lines
- Editing a test: root CLAUDE.md + testing.md loaded = ~65 lines
- At no point are all 4 files loaded simultaneously unless Claude touches files matching every pattern in one session

---

## Example 5: User-Level CLAUDE.md (Applies to All Projects)

Keep behavioral guardrails at user level so they apply everywhere, without burdening each project's CLAUDE.md.

```markdown
# ~/.claude/CLAUDE.md

<!-- Personal global preferences — applies to all projects. -->

## Behavior

**Before implementing:**
- State assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don't pick silently.

**While implementing:**
- Minimum code that solves the problem. No unrequested features or abstractions.
- Touch only what the task requires. Match existing style.
- If you notice unrelated dead code, mention it — don't delete it.

**When verifying:**
- For multi-step tasks, state a plan with explicit verify steps before starting.
- Every changed line must trace directly to the user's request.

## Personal Preferences
- Prefer TypeScript over JavaScript when both are options
- Default test runner: Vitest
- Explain tradeoffs before picking an approach
```

**Why user-level makes sense for behavioral rules:**
- Behavioral guardrails are universal — they apply regardless of project
- Keeping them at user level removes ~20 lines from every project's CLAUDE.md
- They still load every session via `~/.claude/CLAUDE.md`
- Projects can override with long-form behavioral rules if needed

---

## Example 6: Importing AGENTS.md

If a repo maintains AGENTS.md for Cursor, Copilot, or other coding agents:

```markdown
@AGENTS.md

## Claude Code Specific

- Use Plan Mode for changes under `src/billing/`
- Run `npm run typecheck` after edits
- IMPORTANT: Never bypass our pre-commit hooks; fix the underlying issue instead
```

This loads AGENTS.md in full at startup, then appends Claude-specific rules below.

---

## Example 7: Maintainer Comments (Zero Token Cost)

Comments stripped before context injection — leave notes for humans at zero cost:

```markdown
<!-- Last reviewed: 2026-05. Owner: Rana. -->
<!-- Re-audit when: migrating from Supabase to Neon, or any auth refactor. -->
<!-- Context on IMPORTANT rules: see #eng-tooling in Slack. -->

# Project Name
[stack line]

## Constraints
- IMPORTANT: Never commit to main; branch from develop
```

---

## Example 8: Diagnosing a Broken CLAUDE.md

A developer says: "Claude keeps ignoring my CLAUDE.md. I have 400 lines of rules."

**Diagnosis:**
- 400 lines is 2x the target. Claude is likely losing track of rules in the middle.
- Run `/memory` to confirm the file is even loading.
- Run AUDIT mode on the file.

**Likely findings from the audit:**
- 30–50% of lines will fail the Removal Test (Claude wouldn't make concrete mistakes without them)
- 20–30% will fail the Verifiability Test (vague or hedged)
- 10–20% will be path-specific rules that belong in `.claude/rules/`
- A handful will be duplicates or conflicts

**Target state:** Under 200 lines, with path-specific rules offloaded to `.claude/rules/`. Result: Claude follows the rules it actually loads.
