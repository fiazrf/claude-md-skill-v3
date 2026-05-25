# Behavioral Audit Checklist

<!-- This file is unique to v3 — neither the uploaded skill nor the Karpathy repo had this. -->
<!-- It bridges the gap: architecture rules auditing (v1/v2 strength) + -->
<!-- behavioral failure mode detection (Karpathy's strength). -->

Use this when a user reports Claude behaving unexpectedly, or proactively when auditing a CLAUDE.md that doesn't mention behavior.

---

## Step 1 — Identify the Failure Mode

Ask the user: "What is Claude doing that it shouldn't, or not doing that it should?"

Map their answer to a failure category:

| What the user says | Failure category | Karpathy principle |
|---|---|---|
| "Claude added features I didn't ask for" | Over-engineering | Simplicity first |
| "Claude built a whole framework for one thing" | Premature abstraction | Simplicity first |
| "Claude changed code I didn't ask it to touch" | Surgical sprawl | Surgical changes |
| "Claude reformatted my code style while fixing a bug" | Style drift | Surgical changes |
| "Claude assumed the wrong scope and ran with it" | Silent assumption | Think before coding |
| "Claude didn't ask when there were two valid interpretations" | Hidden ambiguity | Think before coding |
| "Claude said it was done but the task wasn't actually verified" | Weak success criteria | Goal-driven execution |
| "Claude keeps asking for clarification mid-task" | Weak task framing (user-side) | Goal-driven execution |
| "Claude deleted unrelated code while editing something" | Orphan cleanup overreach | Surgical changes |
| "Claude changed comments I didn't ask it to change" | Comment drift | Surgical changes |

---

## Step 2 — Check if CLAUDE.md Has the Right Guardrail

For each failure category, check whether the CLAUDE.md has the corresponding rule:

### Think Before Coding — Missing if:
- No rule about stating assumptions
- No rule about presenting multiple interpretations
- No rule about stopping when confused
- No rule about asking before implementing ambiguous requests

### Simplicity First — Missing if:
- No rule about minimum code
- No rule against unrequested features
- No rule against abstractions for single-use code
- No rule defining when complexity is warranted

### Surgical Changes — Missing if:
- No rule about touching only what the task requires
- No rule about matching existing style
- No rule about not deleting unrelated dead code
- No rule distinguishing "your orphans" from "pre-existing dead code"

### Goal-Driven Execution — Missing if:
- No rule about verifying task completion
- No rule about stating a plan before multi-step tasks
- No rule about defining success criteria
- No rule about tracing changed lines to the request

---

## Step 3 — Determine Short Form vs Long Form

**Use short form (~20 lines) when:**
- The user hasn't reported specific behavioral failures
- The project is new and failures haven't accumulated yet
- The user just wants a solid default behavioral floor

**Use long form (~35 lines) when:**
- The user has reported specific, repeated failures from one or more categories
- The project has a history of Claude over-engineering or drive-by refactoring
- A team of developers all use the CLAUDE.md and behavioral consistency matters
- The project involves high-risk areas (billing, auth, database migrations) where behavioral failures are costly

---

## Step 4 — Placement Decision

| Scope | Where to embed |
|---|---|
| Applies to this project only | Root `CLAUDE.md`, `## Behavior` section |
| Applies to all the user's projects | `~/.claude/CLAUDE.md`, `## Behavior` section |
| Already at user level, want project override | Project CLAUDE.md overrides with specific variation |

**Best practice:** Put the short form behavioral layer in `~/.claude/CLAUDE.md` (user-level) so it applies to all projects. Add long-form or project-specific behavioral rules at the project level only when needed.

---

## Step 5 — After Embedding

After embedding behavioral guardrails, verify:

- [ ] Guardrail is in the `## Behavior` section (not scattered)
- [ ] Using short form unless long form is warranted
- [ ] No behavioral rule fails the Verifiability Test (must be actionable)
- [ ] No behavioral rule is a bare prohibition (all paired with what Claude should do instead)
- [ ] Behavioral section doesn't exceed 25% of total file length
- [ ] Budget still under 200 lines total

---

## Common Mistakes When Adding Behavioral Rules

| Mistake | Fix |
|---|---|
| "Don't over-engineer" | Too vague. Use: "No abstractions for single-use code. No features beyond what was asked." |
| "Think before you code" | Too vague. Use: "State assumptions explicitly before implementing. If uncertain, ask." |
| "Be careful with changes" | Too vague. Use: "Touch only what the task requires. Don't improve adjacent code." |
| "Make sure you're done" | Too vague. Use: "Transform tasks into verifiable goals. State verify steps in your plan." |
| Putting behavioral rules as IMPORTANT everywhere | Reserve IMPORTANT for project-specific hard constraints, not behavioral guidelines |
| Adding all four principles when only one is needed | Match the guardrail to the observed failure. Don't pad. |
