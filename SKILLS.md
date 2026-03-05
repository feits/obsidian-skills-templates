# Skills Index

All 13 skills used in this PKM system, with install commands and usage context.

## Planning Skills (5)

Source: [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) — MIT License

Install:
```bash
claude skills install alirezarezvani/claude-skills
# or manually: copy SKILL.md files from skills/planning/ to ~/.claude/skills/
```

| Skill | File | Trigger | When |
|-------|------|---------|------|
| Daily Planning | `skills/planning/obsidian-daily/SKILL.md` | `/obsidian-daily` | Every morning |
| Daily Review | `skills/planning/obsidian-daily-review/SKILL.md` | `/obsidian-daily-review` | End of day |
| Weekly Planning | `skills/planning/obsidian-weekly/SKILL.md` | `/obsidian-weekly` | Monday morning |
| Weekly Review | `skills/planning/obsidian-weekly-review/SKILL.md` | `/obsidian-weekly-review` | Friday afternoon |
| 1:1 Preparation | `skills/planning/obsidian-1on1/SKILL.md` | `/obsidian-1on1 {Name}` | Before any 1:1 |

Full SKILL.md files are included in this repository.

---

## Engineering Skills (5)

Source: Claude Code marketplace — `engineering-skills` and `c-level-skills` packages

Install:
```bash
claude skills install engineering-skills
claude skills install c-level-skills
```

| Skill | Stub | Invoke | When |
|-------|------|--------|------|
| Senior Architect | `skills/engineering/senior-architect/SKILL.md` | `engineering-skills:senior-architect` | Before ADRs, architecture review |
| CTO Advisor | `skills/engineering/cto-advisor/SKILL.md` | `c-level-skills:cto-advisor` | CTO meetings, DORA analysis |
| Tech Stack Evaluator | `skills/engineering/tech-stack-evaluator/SKILL.md` | `engineering-skills:tech-stack-evaluator` | Technology comparisons, TCO |
| Senior DevOps | `skills/engineering/senior-devops/SKILL.md` | `engineering-skills:senior-devops` | CI/CD, DORA metrics automation |
| Senior QA | `skills/engineering/senior-qa/SKILL.md` | `engineering-skills:senior-qa` | QA strategy, test coverage |

Note: Stubs only — install full skills via marketplace.

---

## Obsidian Skills (3)

Source: Claude Code marketplace — `obsidian-skills` package

Install:
```bash
claude skills install obsidian-skills
```

| Skill | Stub | Invoke | When |
|-------|------|--------|------|
| Obsidian Markdown | `skills/obsidian/obsidian-markdown/SKILL.md` | `obsidian:obsidian-markdown` | Any vault note creation/editing |
| Obsidian Bases | `skills/obsidian/obsidian-bases/SKILL.md` | `obsidian:obsidian-bases` | `.base` database views |
| JSON Canvas | `skills/obsidian/json-canvas/SKILL.md` | `obsidian:json-canvas` | `.canvas` mind maps |

Note: Stubs only — install full skills via marketplace.

---

## Priority Order

When multiple skills could apply:

1. **Process skills first:** `senior-architect` or `cto-advisor` (HOW to approach)
2. **Evaluation skills:** `tech-stack-evaluator` (for technology comparisons)
3. **Formatting last:** `obsidian-markdown` (format the output)

**Mandatory ADR sequence:**
1. `engineering-skills:senior-architect`
2. (if tech comparison) `engineering-skills:tech-stack-evaluator`
3. `obsidian:obsidian-markdown`
