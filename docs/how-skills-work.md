# How Skills Work

## What Are Skills?

Skills are structured instruction files that tell Claude Code how to handle specific contexts. They're the equivalent of "system prompts" for particular tasks, loaded when you invoke them.

A skill:
- Has a name and description (in YAML frontmatter)
- Contains detailed instructions for Claude to follow
- Can reference your vault structure, file paths, and workflows
- Maintains context across the conversation session

## The SKILL.md Format

```yaml
---
name: skill-name
description: When and how to use this skill (used by Claude to know when to auto-invoke)
---

# Skill Name

[Detailed instructions for Claude...]
```

## Where Skills Live

```
~/.claude/skills/
  obsidian-daily/SKILL.md        ← planning skills (local)
  obsidian-weekly/SKILL.md
  ...

~/.claude/plugins/cache/
  claude-code-skills/
    engineering-skills/1.0.0/
      senior-architect/SKILL.md  ← engineering skills (from marketplace)
    c-level-skills/1.0.0/
      cto-advisor/SKILL.md
  obsidian-skills/
    obsidian/1.0.1/skills/
      obsidian-markdown/SKILL.md ← obsidian skills (from marketplace)
```

## How to Install

### Planning Skills (from alirezarezvani/claude-skills)

```bash
# Option 1: Via Claude Code marketplace
claude skills install alirezarezvani/claude-skills

# Option 2: Manual installation
mkdir -p ~/.claude/skills/obsidian-daily
cp skills/planning/obsidian-daily/SKILL.md ~/.claude/skills/obsidian-daily/SKILL.md
# Repeat for each skill
```

### Engineering and Obsidian Skills

```bash
# Via Claude Code marketplace
claude skills install engineering-skills
claude skills install c-level-skills
claude skills install obsidian-skills
```

## How to Invoke

```bash
# Planning skills (slash commands)
/obsidian-daily
/obsidian-weekly
/obsidian-1on1 Alice

# Engineering skills (namespaced)
# In Claude Code, reference them in your CLAUDE.md or invoke directly
engineering-skills:senior-architect
c-level-skills:cto-advisor
obsidian:obsidian-markdown
```

## The Vault Write Protocol (Built Into Skills)

All planning skills include this protocol before writing any file:

1. **Compile draft** — Assemble the complete proposed content in memory
2. **Show preview** — Display each section as a markdown block in chat
3. **Request approval** — Ask: "Approve all and save / Adjust section X / Skip section X"
4. **Write only after explicit approval** — Every file write requires your sign-off

This ensures AI acts as a partner, not an autopilot. Every word that enters your vault has passed through your eyes.

## CLAUDE.md — The Vault's Constitution

`CLAUDE.md` is a special file that Claude Code reads at the start of every session. It contains:
- Vault structure and naming conventions
- Language and tone guidelines
- Planning hierarchy rules (the Three-Tier system)
- Anti-duplication checklist
- Skill invocation rules
- ADR lifecycle process
- Stakeholder management protocols

Think of it as the "operating manual" for your vault. Claude reads it and operates within these rules throughout the session.

The `CLAUDE.md` in this repository is a sanitized version of the original vault's CLAUDE.md — company names and personal details removed, but all structure and principles preserved.

## Skill Priority Order

When multiple skills could apply, use this order:

1. **Process skills first** — `senior-architect`, `cto-advisor` (determine HOW to approach)
2. **Implementation skills second** — `tech-stack-evaluator` (execute within approach)
3. **Formatting skills last** — `obsidian-markdown` (format the output)

For ADRs specifically: `senior-architect` → `tech-stack-evaluator` (optional) → `obsidian-markdown`
