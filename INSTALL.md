# claude-md-skill-v3 — Correct Installation

## How Claude Code skills actually work

Skills live in a specific directory. Claude discovers them **automatically** — no CLAUDE.md reference needed. The directory name becomes the `/command`.

---

## Step 1 — Extract the skill file

```bash
# Unzip the .skill file (it's a zip)
unzip claude-md-skill-v3.skill -d ~/Downloads/
# You'll get: claude-md-skill-v3/SKILL.md + references/*.md
```

---

## Install globally (all your projects)

```bash
# Create the personal skills directory
mkdir -p ~/.claude/skills/claude-md-skill-v3/references

# Copy the files
cp ~/Downloads/claude-md-skill-v3/SKILL.md \
   ~/.claude/skills/claude-md-skill-v3/SKILL.md

cp ~/Downloads/claude-md-skill-v3/references/*.md \
   ~/.claude/skills/claude-md-skill-v3/references/
```

That's it. Claude Code auto-discovers it. No CLAUDE.md edit required.

**Verify it loaded:**
```
/claude-md-skill-v3
```
Or just ask: *"help me write my CLAUDE.md"* — Claude will trigger it automatically.

---

## Install per-project only (e.g. Enrouter)

```bash
# From your project root
mkdir -p .claude/skills/claude-md-skill-v3/references

cp ~/Downloads/claude-md-skill-v3/SKILL.md \
   .claude/skills/claude-md-skill-v3/SKILL.md

cp ~/Downloads/claude-md-skill-v3/references/*.md \
   .claude/skills/claude-md-skill-v3/references/
```

---

## Remove old versions

```bash
# Global
rm -rf ~/.claude/skills/clad-md-skill
rm -rf ~/.claude/skills/clad-md-skill-v1
rm -rf ~/.claude/skills/clad-md-skill-v2

# Also remove any broken CLAUDE.md references you added previously:
# Open ~/.claude/CLAUDE.md and delete any line mentioning clad-md-skill
# (The skills section you added pointing to a file path — delete that whole block)
```

---

## Fix the broken CLAUDE.md entry

The line you added before was wrong syntax. Open `~/.claude/CLAUDE.md` and **remove** this block entirely:

```markdown
## Skills
- CLAUDE.md authoring, auditing, and optimization: `~/.claude/skills/claude-md-skill-v3/SKILL.md`
```

Skills are not loaded via CLAUDE.md references. They are discovered automatically from the `~/.claude/skills/` directory. That reference was causing Claude to try to read a file path as a pointer, which was incorrect behavior.

---

## How to invoke

Once installed, Claude triggers it automatically from natural language:

| What you say | What happens |
|---|---|
| "help me write my CLAUDE.md" | Auto-triggers → DRAFT mode |
| "audit my CLAUDE.md" | Auto-triggers → AUDIT mode |
| "my CLAUDE.md is too long" | Auto-triggers → AUDIT/REFINE mode |
| "why does Claude keep over-engineering" | Auto-triggers → BEHAVIORAL mode |
| "Claude forgot my rules after /compact" | Auto-triggers → CONTEXT MANAGEMENT mode |
| "split my CLAUDE.md into path-scoped rules" | Auto-triggers → ARCHITECT mode |
| `/claude-md-skill-v3` | Direct invocation |

---

## Confirm it's working

In Claude Code, run:
```
/skills
```
You should see `claude-md-skill-v3` listed.

Or run `/doctor` to diagnose if it's not appearing.

---

## Final directory structure

```
~/.claude/
└── skills/
    └── claude-md-skill-v3/        ← directory name = /command name
        ├── SKILL.md               ← auto-discovered, no CLAUDE.md needed
        └── references/
            ├── antipatterns.md
            ├── behavioral-audit.md
            ├── examples.md
            └── format-rules.md
```
