# Format Rules — Phrasing & Rewrites

## Imperative Voice

| Weak | Strong |
|---|---|
| "Try to use ES modules" | "Use ES modules; never CommonJS" |
| "You should prefer const" | "Use const; never var" |
| "Generally avoid classes" | "Use functional components; never class components" |
| "It's best to run tests" | "Run tests before every commit" |
| "When possible, use hooks" | "Use hooks for all state management" |
| "Try to keep functions small" | "Functions over 30 lines must be split" |

---

## Prohibition + Alternative

Bare prohibitions cause Claude to halt or ask for clarification. Always pair.

| Orphan | Paired |
|---|---|
| "Never use any" | "Never use any; prefer unknown with type guards" |
| "Don't use --force" | "Never use --force; use --no-ff instead" |
| "Avoid inline styles" | "Never use inline styles; use Tailwind classes" |
| "Don't commit to main" | "Never commit to main; branch from develop" |
| "Never call Supabase directly" | "Never call Supabase outside `/src/lib/api/`" |
| "Don't hardcode IDs" | "Never hardcode carrier IDs; use constants in `/src/constants/`" |

---

## Verifiability — Concrete Beats Vague

Per Anthropic's official guidance, concrete instructions outperform vague ones.

| Vague (rewrite) | Concrete (use) |
|---|---|
| "Format code properly" | "Use 2-space indentation" |
| "Test your changes" | "Run `npm test` before committing" |
| "Keep files organized" | "API handlers live in `src/api/handlers/`" |
| "Write good code" | "Functions over 30 lines must be split" |
| "Handle errors well" | "Use Result<T, E> for fallible operations; never throw" |
| "Clean up when done" | "Remove imports/variables your changes made unused" |

---

## Behavioral Phrasing (Karpathy rules)

These need to be stated as behaviors (what Claude should DO), not prohibitions.

| Anti-pattern | CLAUDE.md phrasing |
|---|---|
| Silent assumption | "State assumptions explicitly before implementing. If uncertain, ask." |
| Over-engineering | "Minimum code that solves the problem. No features beyond what was asked." |
| Drive-by refactor | "Touch only what the task requires. Match existing style." |
| Declaring done prematurely | "Transform tasks into verifiable goals. State a plan with verify steps before starting." |
| Multiple interpretations | "If multiple interpretations exist, present them — don't pick silently." |
| Dead code creep | "If you notice unrelated dead code, mention it — don't delete it." |

---

## Reference vs Embed

| Embed (avoid for large content) | Reference (preferred) |
|---|---|
| [pasting 200 lines of API spec] | "API spec: `docs/api-spec.md` — read when modifying endpoints" |
| `@docs/large-architecture.md` (loads every session) | "Architecture: `docs/architecture.md` — read for system-level changes" |
| [full UI component inventory] | "Component library: `docs/ui-system.md`" |

Note: `@-imports` ARE valid for small companion files (like `@AGENTS.md` or a tiny conventions file). They are NOT a token-saver — imports load every session just like inline content.

---

## Emphasis Hierarchy

Anthropic officially endorses using emphasis to improve adherence. Use it precisely.

- **`IMPORTANT:` or `YOU MUST`** — genuinely critical rules. Max 3–5 per file.
- **Bold** — important but not absolute. Use sparingly.
- Plain text — the majority of instructions.

If every rule is emphasized, none of them are.

---

## Maintainer Notes (Free Tokens)

Block-level HTML comments are stripped before context injection.

```markdown
<!-- Last reviewed: 2026-05 by Rana. Re-audit when migrating from Supabase. -->

## Database
- All queries via `/src/lib/api/`
```

The note costs zero tokens but stays visible when reading the file directly (e.g., on GitHub). Always add one to the top of CLAUDE.md with date and owner.

---

## Token-Saving Rewrites

Each saves 5–15 tokens × every session.

| Before | After |
|---|---|
| "Make sure to always run the typecheck command after you finish making changes" | "Run typecheck after edits" |
| "The state management in this project is handled by Zustand which lives in the stores directory" | "State: `/src/stores/` (Zustand)" |
| "When creating a new branch, please use the following naming convention" | "Branch naming: `feature/[id]-[desc]`" |
| "It is very important that you never directly commit to the main branch under any circumstances" | "IMPORTANT: Never commit to main; branch from develop" |
| "Before implementing, think about whether this is the simplest approach" | "State the simplest approach before implementing; flag complexity" |
