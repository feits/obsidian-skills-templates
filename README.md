# eng-leader-pkm-stack

A personal knowledge management system for engineering leaders, built around Obsidian + Claude Code skills.

> This repository accompanies the LinkedIn article: *"Como construí meu sistema de gestão como Head de Engenharia — e o que aprendi no caminho"*

## What's Inside

```
├── skills/
│   ├── planning/      5 skills for the daily planning cycle
│   ├── engineering/   5 skills for technical leadership decisions
│   └── obsidian/      3 skills for Obsidian file types
├── vault-templates/   Original templates (ADR, Meeting, 1:1, Decision)
├── examples/          Concrete examples of the system in action
├── docs/              Deeper documentation
└── CLAUDE.md          Sanitized vault constitution for Claude Code
```

## The System in 30 Seconds

**Problem:** As an engineering leader, you manage decisions, people, products, and strategy simultaneously. Information ends up scattered across tools, and the same task appears in multiple places.

**Solution:** A three-tier hierarchy with a strict single source of truth rule:

| Layer | Document | Contains | Never Contains |
|-------|----------|---------|----------------|
| Strategic | ADRs, OKRs, DECs | Objectives, decisions, analysis | Dated tasks |
| Weekly | Weekly Index | Navigation, themes, links | Checkboxes |
| Daily | `YYYY-MM-DD.md` | ALL executable tasks | Strategic decisions |

**Rule:** Dated tasks live in ONLY ONE place — the daily note.

## The Tool Stack

| Tool | Role |
|------|------|
| **Readwise/Reader** | Capture: filters external reading into the vault |
| **Obsidian** | Vault: central knowledge base with Git versioning |
| **Granola** | Meetings: auto-transcribes and syncs to vault |
| **Claude Code** | AI layer: planning skills + engineering decision support |

## The 13 Skills

### Planning Cycle (5 skills)

| Skill | Trigger | When | Time |
|-------|---------|------|------|
| Daily planning | `/obsidian-daily` | Every morning | ~10 min |
| Daily review | `/obsidian-daily-review` | End of day | ~5 min |
| Weekly planning | `/obsidian-weekly` | Monday morning | ~15 min |
| Weekly review | `/obsidian-weekly-review` | Friday afternoon | ~20 min |
| 1:1 preparation | `/obsidian-1on1 {Name}` | Before any 1:1 | ~10 min |

### Engineering Leadership (5 skills)

| Skill | Use Case |
|-------|---------|
| `senior-architect` | ADR creation, architecture review |
| `cto-advisor` | CTO meetings, DORA metrics, strategic proposals |
| `tech-stack-evaluator` | Technology comparisons, TCO analysis |
| `senior-devops` | CI/CD strategy, DORA automation |
| `senior-qa` | QA strategy, cost of quality |

### Obsidian File Types (3 skills)

| Skill | File Type | Use Case |
|-------|-----------|---------|
| `obsidian-markdown` | `.md` | Any vault note creation/editing |
| `obsidian-bases` | `.base` | Database views (ADR status, OKR tracking) |
| `json-canvas` | `.canvas` | Mind maps and visual diagrams |

## Quick Start

### 1. Set up the vault structure

```
YourVault/
├── 00 - Dashboard/
├── 01 - Product/ADRs/
├── 05 - Stakeholders/
├── 07 - Meetings/
│   ├── Stakeholders/
│   └── Team/
├── 08 - Daily/
├── 10 - Strategy/
└── Templates/
```

### 2. Copy templates

Copy files from `vault-templates/` to your vault's `Templates/` folder.

### 3. Install planning skills

```bash
# Option A: Via marketplace
claude skills install alirezarezvani/claude-skills

# Option B: Manual
mkdir -p ~/.claude/skills/obsidian-daily
cp skills/planning/obsidian-daily/SKILL.md ~/.claude/skills/obsidian-daily/
# Repeat for each skill in skills/planning/
```

### 4. Install engineering and obsidian skills

```bash
claude skills install engineering-skills
claude skills install c-level-skills
claude skills install obsidian-skills
```

### 5. Add CLAUDE.md to your vault

Copy `CLAUDE.md` from this repo to your vault root. Customize:
- Company/organization names
- Squad names and team structure
- CTO name → your leadership chain
- Folder paths if you use different names
- Language (currently Portuguese-BR)

### 6. Start your first planning session

```bash
# Start Claude Code in your vault directory
cd /path/to/your/vault
claude

# Then invoke the weekly skill (if it's Monday) or daily skill
/obsidian-weekly
# or
/obsidian-daily
```

## Key Concepts

### Vault Write Protocol

Before ANY file write, the system:
1. Compiles full draft in memory
2. Shows each section as preview in chat
3. Asks for explicit approval
4. Writes ONLY after your approval

This ensures you read everything before it enters your vault. AI as partner, not autopilot.

### ADR Mandatory Workflow

Every ADR creation: `senior-architect` → (optional) `tech-stack-evaluator` → `obsidian-markdown`

No ADR should stay in `proposta` or `em-revisão` for more than 2 weeks.

### Granola Integration Rule

Transcripts stay in `Granola/` — never copy them to main vault.
Only processed insights migrate: decisions → ADRs, actions → daily notes, insights → stakeholder profiles.

## Attribution

See [ATTRIBUTION.md](ATTRIBUTION.md) for full attribution.

- Planning skills: [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) (MIT)
- Engineering + C-Level skills: Claude Code marketplace ecosystem
- Obsidian skills: Claude Code marketplace ecosystem
- Vault templates and CLAUDE.md: Original work by the repository author

## License

MIT — use freely, adapt to your context.
