# Engineering & Leadership Skills

These skills provide specialized lenses for technical leadership decisions, architecture, and team management.

## Source

These skills are part of the Claude Code marketplace ecosystem. Install via:

```bash
claude skills install engineering-skills
claude skills install c-level-skills
```

## Skills

### Tier 1 — High Relevance for Engineering Leaders

| Skill | Invoke | When to Use |
|-------|--------|-------------|
| `senior-architect` | `engineering-skills:senior-architect` | Before creating ADRs, reviewing system design, evaluating architectural options |
| `cto-advisor` | `c-level-skills:cto-advisor` | CTO meeting prep, DORA metrics analysis, strategic proposals |
| `tech-stack-evaluator` | `engineering-skills:tech-stack-evaluator` | Technology comparisons, TCO analysis, migration planning |
| `senior-devops` | `engineering-skills:senior-devops` | CI/CD strategy, DORA metrics automation, SLO configuration |
| `senior-qa` | `engineering-skills:senior-qa` | QA strategy, test coverage, cost of quality analysis |

### ADR Workflow (Mandatory)

When creating any ADR, invoke in this order:

1. `engineering-skills:senior-architect` — Enrich options with architectural patterns, NFRs, API contracts, risks
2. `obsidian:obsidian-markdown` — Ensure valid Obsidian formatting

If the ADR involves technology comparison:
3. `engineering-skills:tech-stack-evaluator` — Add TCO analysis and scoring

### Skill Priority

**Process skills first** (they determine HOW to approach the task):
1. `senior-architect` or `cto-advisor` → for the strategic/architectural angle
2. `tech-stack-evaluator` → for technology comparisons
3. `obsidian-markdown` → for Obsidian formatting

## Files

Each skill directory contains a `SKILL.md` stub with:
- Frontmatter (name, description, source)
- Usage context in this PKM system
- Invoke command

The full skill content is available via the Claude Code marketplace.
