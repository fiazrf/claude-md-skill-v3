# claude-md-skill-v3

A Claude Code skill for writing, auditing, and fixing `CLAUDE.md` files and the `.claude/` memory system.

Auto-triggers from natural language — no slash command needed.

---

## What it does

| What you say | What happens |
|---|---|
| "help me write my CLAUDE.md" | DRAFT mode — builds a clean CLAUDE.md from scratch |
| "audit my CLAUDE.md" | AUDIT mode — finds bloat, conflicts, missing rules |
| "my CLAUDE.md is too long" | REFINE mode — trims to under 200 lines without losing signal |
| "why does Claude keep over-engineering" | BEHAVIORAL mode — diagnoses and fixes the guardrails |
| "Claude forgot my rules after /compact" | CONTEXT MANAGEMENT mode — explains what survives /compact and what doesn't |
| "split my CLAUDE.md into path-scoped rules" | ARCHITECT mode — restructures into `.claude/rules/*.md` with `paths:` frontmatter |
| `/claude-md-skill-v3` | Direct invocation |

---

## Install

### Global (all projects)

```bash
mkdir -p ~/.claude/skills/claude-md-skill-v3/references

cp SKILL.md ~/.claude/skills/claude-md-skill-v3/SKILL.md
cp references/*.md ~/.claude/skills/claude-md-skill-v3/references/
```

Claude Code auto-discovers it. No CLAUDE.md edit required.

### Per-project only

```bash
mkdir -p .claude/skills/claude-md-skill-v3/references

cp SKILL.md .claude/skills/claude-md-skill-v3/SKILL.md
cp references/*.md .claude/skills/claude-md-skill-v3/references/
```

### Verify it loaded

```
/skills
```

You should see `claude-md-skill-v3` listed. If not, run `/doctor`.

---

## Repo structure

```
claude-md-skill-v3/
├── README.md
├── INSTALL.md                  ← detailed install + troubleshooting
├── SKILL.md                    ← the skill (auto-discovered by Claude Code)
└── references/
    ├── antipatterns.md         ← common CLAUDE.md mistakes
    ├── behavioral-audit.md     ← Karpathy-style behavioral guardrail audit
    ├── examples.md             ← annotated before/after examples
    └── format-rules.md         ← formatting and token-budget rules
```

---

## Key facts the skill knows

- Session loading order (user → project → rules → @-imports → path-scoped)
- Why rules stop working after `/compact` and how to fix it
- The 200-line adherence cliff — files over 200 lines lose rule compliance
- Path-scoped rules (`.claude/rules/*.md` with `paths:` frontmatter) are the only mechanism that genuinely reduces per-session token cost
- `IMPORTANT` / `YOU MUST` emphasis measurably improves adherence when used sparingly
- `AGENTS.md` is not read by Claude Code — must be `@`-imported
- Karpathy's four AI failure modes: silent assumptions, over-engineering, scope creep, no verification loop

See `INSTALL.md` for troubleshooting.
