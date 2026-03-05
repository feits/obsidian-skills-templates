# ADR Lifecycle

## States

```
proposta → em-revisão → aceita → implementada → arquivada
                      ↘ rejeitada
```

| State | Meaning | Who Advances |
|-------|---------|-------------|
| `proposta` | Created, awaiting review | Author |
| `em-revisão` | Under discussion with participants | ADR Review Board |
| `aceita` | Decision made, implement | Decision maker |
| `rejeitada` | Will not be implemented | Decision maker |
| `implementada` | Technically complete | Tech Lead |
| `arquivada` | Superseded or obsolete | Head of Eng |

## Mandatory Skill Sequence

Before saving any new or updated ADR:

1. `engineering-skills:senior-architect` — Enrich options with architectural patterns, NFRs, API contracts
2. `obsidian:obsidian-markdown` — Ensure valid Obsidian formatting
3. (Optional) `engineering-skills:tech-stack-evaluator` — If comparing technologies

## Critical Rule: 2-Week Maximum

> No ADR should remain in `proposta` or `em-revisão` for more than **2 weeks** without an explicit decision.

If exceeded, escalate or force a decision — prolonged indecision is visible to leadership.

## Dataview Query — Overdue ADRs

Add this to your Dashboard or Home note to monitor ADR health:

```dataview
TABLE status, file.mtime as "Last Modified"
FROM "01 - Product/ADRs"
WHERE status = "proposta" OR status = "em-revisão"
SORT file.mtime ASC
```

ADRs sorted by oldest-first — the ones at the top need immediate attention.

## Example ADR Structure

```yaml
---
title: ADR-001 Authentication Architecture
tags:
  - adr
  - architecture
  - authentication
status: proposta
priority: alta
squad: [your-squad]
scope_for_user: owner
---
```

```markdown
# ADR-001: Authentication Architecture

## Status

**Proposta** | Aceita | Rejeitada | Implemented | Arquivada

> [!info] Decision Deadline
> This proposal must be decided by: **2026-02-24** (max 2 weeks from creation)

## Context

[What problem are we solving? What constraints exist?]

## Decision

"We will adopt [CHOSEN OPTION] because [MAIN REASONS]."

## Options Considered

### Option 1: [Name]
**Pros:** ...
**Cons:** ...

### Option 2: [Name]
**Pros:** ...
**Cons:** ...

## Decision Criteria

| Criteria | Weight | Option 1 | Option 2 |
|----------|--------|----------|----------|
| Security | High | ⭐⭐⭐ | ⭐⭐ |
| Complexity | Medium | ⭐⭐ | ⭐⭐⭐ |
| Cost | Low | ⭐⭐⭐ | ⭐⭐ |

## Consequences

### Positive
- ...

### Negative
- ...

### Risks
- ...

## Next Steps

> [!todo] Next actions (high level — no dates here)
> - Validate with technical stakeholders
> - Present to ADR Review Board

**Scheduled actions:** [[YYYY-MM-DD#ADR-001]]

## Participants

| Name | Role |
|------|------|
| [Name] | Decision Maker |
| [Name] | Consulted |
| [Name] | Informed |

## History

| Date | Author | Change |
|------|--------|--------|
| YYYY-MM-DD | [Name] | Creation |
```

## ADR Review Board

**Minimum participants:** Head of Eng + Tech Lead + Business representative (if applicable)

**Format:** 30 min async (comments in doc) or sync (quick meeting)

**Output:**
- Updated status
- Decision maker recorded in Participants table
- Date in History
