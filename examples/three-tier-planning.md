# Three-Tier Planning: A Concrete Example

## The Problem This Solves

Before this system, the same task appeared in multiple places:

```
Strategic doc: "- [ ] Review API design before Thursday"
Weekly index:  "- [ ] Review API design"
Slack:         "TODO: review API design"
Email:         "Remind: API design review"
```

Result: 4 places to update, guaranteed inconsistency, anxiety about which one is "true."

## The Three Layers

### Layer 1: Strategic (Months/Quarters)

**Documents:** OKRs, ADRs, DECs in `01 - Product/` and `10 - Strategy/`

**Contains:**
- High-level objectives without dates
- Architectural decisions and their rationale
- Key results with target metrics

**Never contains:**
- Dated checkboxes
- Daily action items
- "Do X by Friday" type tasks

**Example — ADR:**
```markdown
## Next Steps

> [!todo] Next actions (high level — no dates here)
> - Validate with technical stakeholders
> - Present to ADR Review Board
> - Update status after decision

**Scheduled actions:** [[2026-02-10#ADR-002 Review]]
```

Note: `[[2026-02-10#ADR-002 Review]]` is a LINK to the daily note, not a task here.

---

### Layer 2: Weekly (7-day scope)

**Documents:** `00 - Dashboard/Weekly Index - Week DD-DD MMM.md`

**Contains:**
- Week's strategic objectives (2-4)
- Links to daily notes (not tasks!)
- Important events and meetings for the week
- Capacity overview

**Never contains:**
- Checkboxes or task lists
- Dated action items
- Copies of tasks from strategic docs

**Example — Weekly Index:**
```markdown
## Week Focus

**Primary objective:** Close ADR-002 decision

## Day Distribution

| Day | Focus | Daily Note |
|-----|-------|-----------|
| Monday | Critical: ADR prep | [[2026-02-10]] |
| Tuesday | Execution | [[2026-02-11]] |
| Wednesday | Stakeholder sync | [[2026-02-12]] |
| Thursday | Decision + review | [[2026-02-13]] |
| Friday | Wrap-up | [[2026-02-14]] |
```

---

### Layer 3: Daily (Execution)

**Documents:** `08 - Daily/YYYY-MM-DD.md`

**Contains:** ALL executable tasks for the day — single source of truth

**Example — Daily Note:**
```markdown
# Daily — 2026-02-10

## Critical Tasks — Morning 🔴

- [ ] Review ADR-002 options with tech lead (2h)
  > [!info] Context: [[ADR-002 Payment Platform]] — decision expected by 02-14
- [ ] Prep slides for Thursday's stakeholder meeting (1h)

## Important — Afternoon 🟡

- [ ] 1:1 with [team member] — career development topic (30min)
  > [[1-1 [Name] - 2026-02-10]]
- [ ] Review PR from Squad Platforms (30min)

## If Time Allows 🟢

- [ ] Read Readwise highlights from this week
```

## The Anti-Duplication Checklist

Before saving any document with tasks:

- [ ] **Search vault:** Does this task exist somewhere else?
- [ ] **Check layer:** Is this the right document for this task?
  - Strategic (ADR/DEC)? → High level, no dates
  - Weekly (Index)? → Links only, no tasks
  - Daily (YYYY-MM-DD)? → Concrete tasks
- [ ] **Verify uniqueness:** Task appears in ONLY ONE place
- [ ] **Add links:** Other docs reference via wikilinks, not copies

## How the Layers Connect

```
ADR-002 Payment Platform
  → "Scheduled actions: [[2026-02-10#ADR-002 Review]]"
  → links TO the daily note

Weekly Index - Week 10-14 Feb
  → "| Monday | Critical: ADR prep | [[2026-02-10]] |"
  → links TO the daily note

Daily Note 2026-02-10
  → "- [ ] Review ADR-002 options with tech lead (2h)"
  → IS the task (single source of truth)
```

Each layer REFERENCES the layer below — never duplicates.
