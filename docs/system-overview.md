# System Overview: The Three-Tier Planning Hierarchy

## Core Principle: Single Source of Truth

The most important rule of this system: **dated tasks live in ONLY ONE place — the daily note for that day.**

Every other document (ADRs, decisions, weekly index, meeting notes) references the daily note via wikilinks. It never duplicates the task.

## The Three Layers

```
┌─────────────────────────────────────────────────────┐
│  STRATEGIC LAYER (Months/Quarters)                  │
│  OKRs, ADRs, DECs                                   │
│  → Direction and analysis, NO dated tasks           │
│  → Reference daily notes: [[YYYY-MM-DD#section]]    │
└─────────────────────────────────────────────────────┘
                        ↓ links to
┌─────────────────────────────────────────────────────┐
│  WEEKLY LAYER (7-day scope)                         │
│  Weekly Index - Week DD-DD MMM.md                   │
│  → Navigation dashboard, themes, focus              │
│  → Links to daily notes, NEVER checkboxes           │
└─────────────────────────────────────────────────────┘
                        ↓ links to
┌─────────────────────────────────────────────────────┐
│  DAILY LAYER (Execution)                            │
│  YYYY-MM-DD.md                                      │
│  → ALL executable tasks live here                   │
│  → Single source of truth for action items          │
└─────────────────────────────────────────────────────┘
```

## Document Responsibility Matrix

| Document Type | Contains | NEVER Contains |
|---------------|---------|----------------|
| OKRs | Quarterly objectives, Key Results | Daily tasks with dates |
| ADRs/DECs | Decisions, analysis, high-level phases | Dated checkboxes |
| Weekly Index | Links, themes, navigation | Task checkboxes |
| Daily Notes | ALL executable tasks | Strategic decisions |

## Vault Structure

```
YourVault/
├── 00 - Dashboard/          ← Weekly indexes
├── 01 - Product/            ← ADRs and product decisions
│   └── ADRs/
├── 02 - Team/               ← Team structure, people profiles
├── 03 - Processes/          ← Process documentation
├── 04 - AI & Productivity/  ← AI adoption, tools
├── 05 - Stakeholders/       ← Stakeholder profiles
│   ├── 00 - Overview/       ← Stakeholder Map, Relationship Plan
│   ├── Leadership/
│   ├── Peers/
│   └── Business/
├── 06 - Operational/        ← Incidents, risk registry
├── 07 - Meetings/           ← Meeting notes by squad/person
│   ├── Stakeholders/{Name}/
│   └── Team/{Name}/
├── 08 - Daily/              ← Daily notes and weekly reviews
├── 09 - Career/             ← Personal career development
├── 10 - Strategy/           ← Strategic decisions, OKRs
├── Templates/               ← Reusable templates
├── Granola/                 ← Auto-synced meeting transcripts
└── Readwise/                ← Auto-synced reading highlights
```

## The Anti-Pattern to Avoid

```
❌ WRONG: Same task in multiple places
  ADR-001:      "- [ ] Review options by Feb 10"
  Weekly Index: "- [ ] Review ADR-001"
  Slack:        "TODO: ADR review"
  Daily Note:   "- [ ] ADR-001 review"

✅ CORRECT: Task lives only in Daily Note
  ADR-001:      "Scheduled actions: [[2026-02-10#ADR-001 review]]"
  Weekly Index: "| Monday | ADR prep | [[2026-02-10]] |"
  Daily Note:   "- [ ] Review ADR-001 options with team (2h)"
```

## Key Workflow Patterns

### Morning: Start with the Daily Note
1. Open Weekly Index → click link to today's daily note
2. Run `/obsidian-daily` to aggregate pending items and create plan
3. Execute: check off tasks as you complete them

### Evening: Update the Daily Note
1. Run `/obsidian-daily-review` to capture accomplishments and learnings
2. Note tomorrow's priorities in "Next Steps"

### Monday: Plan the Week
1. Run `/obsidian-weekly` to create Weekly Index
2. Skill aggregates carry-overs, meeting actions, ADRs with deadlines

### Friday: Review the Week
1. Run `/obsidian-weekly-review` to aggregate all daily notes
2. Update OKR scores manually
3. Process any unprocessed Granola meetings

### Before Any 1:1:
1. Run `/obsidian-1on1 {Name}` at least 10 minutes before
2. Skill aggregates context from 6 sources automatically
3. Review generated prep document

## Granola Integration

Meeting transcripts from Granola auto-sync to `Granola/` directory.

**Rule:** Transcripts STAY in `Granola/` — never copy them to the main vault.

Only processed insights migrate:
- Decisions → ADRs or DECs
- Actions assigned to your teams → Daily notes
- Stakeholder insights → Profile updates
- Squad meeting notes → Meeting notes folder

**Processing window:** Within 24 hours of the meeting.
