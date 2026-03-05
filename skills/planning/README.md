# Planning Skills

These 5 skills cover the complete planning cycle for an engineering leader using Obsidian.

## Source

All planning skills come from the [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) repository (MIT License). The full SKILL.md files are included here for reference.

## Install

```bash
# Install via Claude Code (run inside your vault directory)
claude mcp add alirezarezvani/claude-skills
```

Or copy the SKILL.md files to `~/.claude/skills/{skill-name}/SKILL.md`.

## Skills

| Skill | Trigger | When | Duration |
|-------|---------|------|----------|
| `obsidian-daily` | `/obsidian-daily` | Every morning | ~10 min |
| `obsidian-daily-review` | `/obsidian-daily-review` | End of day | ~5 min |
| `obsidian-weekly` | `/obsidian-weekly` | Monday morning | ~15 min |
| `obsidian-weekly-review` | `/obsidian-weekly-review` | Friday afternoon | ~20 min |
| `obsidian-1on1` | `/obsidian-1on1 {Name}` | Before any 1:1 | ~10 min |

## How They Work Together

```
/obsidian-weekly (Monday)
  ↓ creates Weekly Index
/obsidian-daily (each morning)
  ↓ reads Weekly Index + creates Daily Note
/obsidian-daily-review (each evening)
  ↓ updates Daily Note with accomplishments
/obsidian-weekly-review (Friday)
  ↓ aggregates all Daily Notes → Review document
/obsidian-1on1 {Name} (before meetings)
  ↓ aggregates context from 6 sources → 1:1 prep doc
```

## Vault Structure Expected

```
YourVault/
├── 00 - Dashboard/          ← Weekly Index lives here
│   └── Índice Rápido - Semana DD-DD MMM.md
├── 07 - Meetings/           ← 1:1 notes live here
│   ├── Stakeholders/{Name}/
│   └── Team/{Name}/
└── 08 - Daily/              ← Daily Notes and Reviews live here
    ├── YYYY-MM-DD.md
    └── Review - Semana DD-DD MMM.md
```

## Customization

The skills are designed for Portuguese (Brazil) and a specific vault structure. To adapt:

1. Change language references in SKILL.md (search for Portuguese phrases)
2. Update folder paths to match your vault structure
3. Adjust date formats if needed
