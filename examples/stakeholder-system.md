# Stakeholder Management System

## The Dual-Document Approach

Every stakeholder has TWO types of documents:

```
05 - Stakeholders/{Category}/{Name}.md  ← Static profile (durable context)
07 - Meetings/Stakeholders/{Name}/      ← 1:1 folder (temporal context)
  └── 1-1 {Name} - YYYY-MM-DD.md       ← Individual meeting files
```

### What Goes Where

| Location | Content | Update Frequency |
|----------|---------|-----------------|
| **Profile** | Role, interdependence, expectations, relationship summary | After each 1:1 (synthesis) |
| **1:1 files** | Prep, meeting notes, specific actions | During/after each meeting |

## The 15-Minute Post-1:1 Ritual

This is the most critical habit. Immediately after any 1:1, before moving to the next activity:

1. Fill meeting notes in the 1:1 file
2. Register actions in the actions table (with owner and deadline)
3. **Update stakeholder profile:**
   - "Contexto Atualizado" section (priorities, concerns, relationship state)
   - "Último 1:1" field (link + summary)
   - "Próximo 1:1" field (date and planned topics)
   - Add row to "1:1s Realizados" history table
4. Create tasks in daily notes (if applicable)
5. Send follow-up to stakeholder (if appropriate)

Done consistently, this eliminates the problem of arriving at a 1:1 without knowing what was agreed in the previous one.

## Stakeholder Profile Structure

```markdown
---
title: [Name] - Stakeholder Profile
tags:
  - stakeholder
  - [category]
---

# [Name]

## Profile
- **Role:** [Title]
- **Area:** [Department]
- **Relationship since:** [Date]

## Current Context

> [!note] Updated: YYYY-MM-DD
> - Current priorities: ...
> - Current concerns: ...
> - Relationship state: [Strong/Neutral/Needs attention]

## Interdependence

**Level:** High/Medium/Low
**Impact:** [How they affect your work and vice versa]

## Relationship

| Field | Value |
|-------|-------|
| 1:1 frequency | Monthly |
| Priority | High/Medium/Low |
| Status | Active |
| Channel | Video call |

## What They Need From Me

- [Expectation 1]
- [Expectation 2]

## What I Need From Them

- [Need 1]
- [Need 2]

## Last 1:1

**Date:** [[1-1 {Name} - YYYY-MM-DD]]
**Summary:** [2-3 sentences]

## Next 1:1

**Planned:** YYYY-MM-DD
**Planned topics:**
- [Topic 1]
- [Topic 2]

## 1:1 History

| File | Date | Summary |
|------|------|---------|
| [[1-1 {Name} - YYYY-MM-DD]] | YYYY-MM-DD | [Brief] |

[See all 1:1s →](../../../07 - Meetings/Stakeholders/{Name}/)
```

## Using the /obsidian-1on1 Skill

The `/obsidian-1on1` skill aggregates context from 6 sources automatically:

1. Last 1:1 file and pending follow-ups
2. Stakeholder profile
3. Daily note mentions (last 14 days)
4. Related tasks and actions
5. Recent meetings (last 30 days)
6. Related documents (ADRs, DECs, projects)

**When to use manual vs. skill:**
- Manual prep: First 1:1, complex meetings, prep needed days in advance
- Skill: Recurring 1:1s, automatic context sufficient, save time

## Stakeholder Scope Levels

When documents relate to stakeholders outside your direct management:

| Level | Usage | Creates Tasks? |
|-------|-------|----------------|
| `owner` | Your teams directly responsible | Yes |
| `contributor` | Your teams participate, don't own | Yes (partial) |
| `observer` | You monitor progress, no action needed | No |
| `informed` | FYI only, no involvement expected | No |

Add to frontmatter:
```yaml
scope_for_user: observer  # for informational stakeholder meetings
```
