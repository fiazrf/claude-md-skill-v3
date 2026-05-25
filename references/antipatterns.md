# Anti-Patterns

Documented failure modes from Anthropic's official documentation, Karpathy's systematic observations, and real-world production CLAUDE.md usage.

---

## Architecture Anti-Patterns

### 1. The Over-Specified Monster

**What:** 500–2,000 line CLAUDE.md attempting to cover every scenario.
**Effect:** Per Anthropic: "If your CLAUDE.md is too long, Claude ignores half of it because important rules get lost in the noise."
**Fix:** Cut to under 200 lines. Move path-specific rules to `.claude/rules/` with `paths:` frontmatter. Move docs to `docs/`. Move workflows to `.claude/skills/`.

---

### 2. The Vague Directive

**What:** Rules that aren't concrete enough to verify.
**Examples:** "Write clean code", "Format properly", "Handle errors well", "Use good naming"
**Effect:** Claude can interpret these any way and still claim compliance.
**Fix:** Rewrite as concrete and verifiable. "Use 2-space indentation" not "Format code properly."

---

### 3. The Hedge

**What:** Weak language that creates ambiguity.
**Examples:** "try to", "when possible", "generally", "prefer", "it's usually best to"
**Effect:** Claude treats hedged rules as optional. Hedges are opt-outs.
**Fix:** Imperative voice. Remove every hedge word. "Try to use ES modules" → "Use ES modules; never CommonJS."

---

### 4. The Orphan Prohibition

**What:** "Never do X" with no alternative provided.
**Effect:** Claude halts, asks for clarification, or picks an arbitrary substitute.
**Fix:** Always pair: "Never do X; do Y instead." Always.

---

### 5. The @-Import Misconception

**What:** Using `@-imports` thinking they reduce context.
**Reality:** Per Anthropic: "Splitting into `@path` imports helps organization but does NOT reduce context, since imported files load at launch."
**Fix:** For per-session token savings, use `.claude/rules/<topic>.md` WITH `paths:` frontmatter. Imports only save tokens if the imported file wouldn't have been loaded anyway.

---

### 6. The Conflicting Sources

**What:** Rules in CLAUDE.md contradict rules in `.claude/rules/`, in nested CLAUDE.md, or in auto memory.
**Effect:** Per Anthropic: "If two rules contradict each other, Claude may pick one arbitrarily."
**Fix:** Run `/memory` to see all loaded sources. Reconcile conflicts explicitly.

---

### 7. The Stale File

**What:** CLAUDE.md written at project start, never updated as architecture evolves.
**Effect:** Stale rules conflict with actual codebase, confusing Claude about which is authoritative.
**Fix:** Per Anthropic: "Treat CLAUDE.md like code: review it when things go wrong, prune it regularly." Add `<!-- Last reviewed: [date] -->` maintainer comment at the top.

---

### 8. The Documentation Dump

**What:** CLAUDE.md explains how the system works (architecture, history, design rationale) instead of telling Claude how to behave.
**Effect:** Wastes context on content Claude doesn't need to act correctly.
**Fix:** Move docs to `docs/`. CLAUDE.md = behavioral directives only. Reference docs as pointer text: "Full spec: `docs/spec.md` — read when modifying X."

---

### 9. The Linter Duplicate (Nuanced)

**What:** Restating ESLint/Prettier/TypeScript rules verbatim.
**Reality:** Mixed. The anti-pattern only applies when:
- Tooling already enforces it AND Claude has never violated it
- It's a low-level formatting rule (indentation, semicolons) that Prettier handles invisibly
**Keep the rule when:**
- It's a preference Claude might default differently on
- Adherence has been a real problem
- The rule guides Claude's intent even if tooling catches the output
**Fix:** Keep enforceable rules that change Claude's behavior. Drop rules where tooling silently corrects the output anyway.

---

### 10. The Emphasis Inflation

**What:** Marking every rule with IMPORTANT or YOU MUST.
**Effect:** Emphasis loses meaning. Per Anthropic, emphasis tunes adherence — but only when used selectively.
**Fix:** Reserve IMPORTANT / YOU MUST for ≤5 genuinely critical rules per file. Plain text for the rest.

---

### 11. The AGENTS.md Confusion

**What:** Assuming Claude Code reads AGENTS.md.
**Reality:** Per Anthropic: "Claude Code reads CLAUDE.md, not AGENTS.md."
**Fix:** If repo has AGENTS.md, top of CLAUDE.md should be `@AGENTS.md` followed by Claude-specific additions.

---

### 12. The Subdirectory Surprise

**What:** Putting critical rules in nested `<subdir>/CLAUDE.md` and assuming they always apply.
**Reality:** Subdirectory CLAUDE.md files load on demand only when Claude reads files in that subdir. They DO NOT survive `/compact`.
**Fix:** Critical universal rules go in root CLAUDE.md. Nested files for subdirectory-specific guidance only.

---

## Behavioral Anti-Patterns (Karpathy)

These are not CLAUDE.md authoring mistakes — they are Claude's default behavioral failure modes that CLAUDE.md can fix.

---

### 13. The Silent Assumption

**What:** Claude picks one interpretation of an ambiguous request and runs with it without telling you.
**Example:** "Add an export feature" → Claude exports all users to CSV at a hardcoded path with all fields, without asking about scope, format, or sensitive data.
**Effect:** Work gets done in the wrong direction. User has to redirect, rewrite, or undo.
**Fix (in CLAUDE.md):** Add the "Think before coding" guardrail. "State assumptions explicitly. If uncertain, ask. If multiple interpretations exist, present them — don't pick silently."

---

### 14. The Over-Abstraction

**What:** Claude builds a full abstraction layer for a single use case.
**Example:** "Add a discount function" → Claude produces DiscountStrategy (abstract), PercentageDiscount, FixedDiscount, DiscountCalculator, DiscountConfig — 50+ lines for one calculation that needed 4.
**Effect:** Unmaintainable complexity that nobody asked for, introduced in the first pass.
**Fix (in CLAUDE.md):** Add the "Simplicity first" guardrail. "No abstractions for single-use code. No features beyond what was asked. If 200 lines could be 50, flag it and ask."

---

### 15. The Drive-By Refactor

**What:** Claude "improves" adjacent code while doing the requested change.
**Example:** "Fix the bug where empty emails crash the validator" → Claude fixes the bug but also changes single quotes to double, adds type hints, reformats whitespace, adds a docstring, and restructures a return statement.
**Effect:** Noisy diffs, style drift, risk of introducing new bugs in code that wasn't supposed to change.
**Fix (in CLAUDE.md):** Add the "Surgical changes" guardrail. "Touch only what the task requires. Don't improve adjacent code, comments, or formatting. Match existing style."

---

### 16. The Verification Vacuum

**What:** Claude completes a task without defining what "done" looks like, then declares success.
**Example:** "Refactor the auth module" → Claude refactors, reports "done" — but tests weren't run and a race condition was introduced.
**Effect:** Bugs shipped. Rework required. Trust eroded.
**Fix (in CLAUDE.md):** Add the "Goal-driven execution" guardrail. "Transform tasks into verifiable goals. For multi-step tasks, state a plan with explicit verify steps before starting."
