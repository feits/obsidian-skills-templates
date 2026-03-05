# Vault Templates

Original templates from the PKM vault, adapted for generic use.

## Available Templates

| Template | Use For | Location in Vault |
|----------|---------|------------------|
| `Template ADR.md` | Architecture Decision Records | `01 - Product/ADRs/` |
| `Template Reunião.md` | General meeting notes | `07 - Meetings/{Squad}/` |
| `Template 1-1 Stakeholder.md` | Stakeholder 1:1 meetings | `07 - Meetings/Stakeholders/{Name}/` |
| `Template Decisão.md` | Strategic decisions (lighter than ADR) | `10 - Strategy/` |

## How to Use

1. Copy the template to the appropriate vault location
2. Rename following the naming convention (see main README)
3. Fill in the YAML frontmatter fields
4. Invoke `obsidian:obsidian-markdown` skill before saving major edits

## Template ADR.md

Key fields:
- `status`: `proposta` → `em-revisão` → `aceita`/`rejeitada` → `implementada` → `arquivada`
- `squad`: Which squad(s) are affected
- `scope_for_user`: Your involvement level (`owner`/`contributor`/`observer`/`informed`)

**ADR Lifecycle Rule:** No ADR should stay in `proposta` or `em-revisão` for more than 2 weeks without an explicit decision.

## Template 1-1 Stakeholder.md

This template doubles as a preparation document AND a note-taking document during the meeting.

Key sections:
- **Preparação**: Fill before the meeting
- **Notas da Reunião**: Fill during the meeting
- **Ações**: Fill at the end — before leaving the meeting
- **Pós-Reunião ✅**: Checklist to complete within 15 minutes after

## Template Decisão.md

Use for decisions that don't warrant a full ADR — simpler in scope, or purely operational.

ADR vs. Decisão:
- ADR: Architectural, affects multiple teams, long-term impact, requires Review Board
- Decisão: Operational, single team, reversible, can be decided by one person
