# CLAUDE.md

This file provides guidance to Claude Code when working with an Obsidian personal knowledge management vault for engineering leadership.

> **Note:** This is a sanitized version of the author's personal vault CLAUDE.md. Company names, personal names, and project-specific details have been replaced with generic placeholders (`[COMPANY]`, `[CTO]`, `[SQUAD-A]`, `[SQUAD-B]`). Adapt these to your context.

## Vault Overview

This is an Obsidian personal knowledge management vault focused on professional leadership work at `[COMPANY]`. The vault contains strategic documentation, team management notes, meeting transcripts, and career development tracking.

## Repository Structure

```
YourVault/
├── 00 - Dashboard/       ← High-level overviews and canvas-based planning
├── 01 - Product/         ← Product strategy, ADRs, technical decisions
├── 02 - Team/            ← Team structure, org charts, squad info, people management
├── 03 - Processes/       ← Process documentation, quality, observability, metrics
├── 04 - AI/              ← AI adoption strategy, productivity metrics
├── 05 - Stakeholders/    ← Stakeholder profiles, relationship management, 1:1 tracking
│   ├── 00 - Overview/
│   ├── Leadership/
│   ├── Peers/
│   └── Business/
├── 06 - Operational/     ← Incident tracking, operations, risk registry
├── 07 - Meetings/        ← Meeting notes organized by squad/topic
├── 08 - Daily/           ← Daily journal entries (YYYY-MM-DD format)
├── 09 - Career/          ← Personal career development, competencies, feedback
├── 10 - Strategy/        ← Strategic decisions and OKRs
├── Templates/            ← Reusable templates
├── Granola/              ← Auto-synced meeting transcripts from Granola app
└── Readwise/             ← Auto-synced highlights from Readwise
```

## Planning and Task Management

### Three-Tier Planning Hierarchy

**Strategic Layer (Months/Quarters):**
- Documents: OKRs, ADRs, DECs in `10 - Strategy/` and `01 - Product/`
- Content: Decisions, analysis, high-level phases WITHOUT dates
- Anti-duplication: Use `**Scheduled actions:** [[2026-02-10]]` instead of dated checkboxes

**Weekly Layer (Weekly scope):**
- Documents: `00 - Dashboard/Weekly Index - Week DD-DD MMM`
- Content: Navigation dashboard, themes, weekly focus
- Anti-duplication: NEVER add checkboxes — only links to daily notes

**Daily Layer (Daily execution):**
- Documents: `08 - Daily/YYYY-MM-DD.md`
- Content: ALL executable tasks for the day (single source of truth)
- Anti-duplication: Dated tasks live ONLY in daily notes

### Task Ownership Rules (CRITICAL)

**Golden Rule: Single Source of Truth**
- ✅ Dated tasks live ONLY in Daily Notes
- ❌ NEVER duplicate checkboxes in Weekly Index or strategic docs
- ✅ Use links: `→ [[2026-02-10#1. ADR Review]]`
- ❌ Do not copy: `- [ ] Review ADR` in multiple places

**Document Responsibilities:**

| Type | Contains | NEVER Contains |
|------|---------|----------------|
| OKRs | Quarterly objectives, Key Results | Daily tasks with dates |
| ADRs/DECs | Decisions, analysis, phases | Dated checkboxes |
| Weekly Index | Links, themes, navigation | Task checkboxes |
| Daily Notes | ALL executable tasks | Strategic decisions |

**Anti-Duplication Checklist:**

Before saving any document with tasks:
- [ ] **Search vault:** Does this task exist elsewhere?
- [ ] **Check layer:** Is this the right document?
  - Strategic (ADR/DEC)? → High level, no dates
  - Weekly (Index)? → Links only, no tasks
  - Daily (YYYY-MM-DD)? → Concrete tasks
- [ ] **Verify uniqueness:** Task appears in ONLY ONE place
- [ ] **Add links:** Other docs reference via wikilinks

## Granola → Vault Integration Workflow

### Main Rule

> Transcripts stay in `Granola/Transcripts/` and are NEVER copied to main vault. Only processed insights migrate.

### Meeting Classification

| Meeting Type | Action | Vault Destination |
|-------------|--------|------------------|
| 1:1 Stakeholder | Update profile + 1:1 file | `05 - Stakeholders/{Name}/` + `07 - Meetings/Stakeholders/{Name}/` |
| 1:1 Team (direct report) | Record in 1:1 file | `07 - Meetings/Team/{Name}/` |
| Technical decision | Create/update ADR or DEC | `01 - Product/ADRs/` or `10 - Strategy/` |
| Squad meeting | Create meeting note | `07 - Meetings/{Squad}/` |
| Strategic alignment | Update OKRs or stakeholder | `10 - Strategy/` or relevant profile |
| Informational/update | No action needed | Leave only in Granola |

### Process (24h Window)

1. **Check** — Open `Granola/` and identify unprocessed meetings
2. **Classify** — Determine meeting type using table above
3. **Extract** — Copy only: decisions, actions assigned to you/your team, stakeholder insights
4. **Record** — Insert in correct vault destination
5. **Mark** — Add processing note in daily journal

### Weekly Ritual (Friday)

During weekly review, check Granola for the week:
- [ ] All meetings classified?
- [ ] Stakeholder 1:1s → profiles updated?
- [ ] Technical decisions → ADRs created/updated?
- [ ] Actions assigned to me → tasks in daily notes?
- [ ] Informational meetings → consciously ignored?

## YAML Frontmatter Standards

```yaml
---
title: Document Title
tags:
  - category1
  - category2
status: proposta|em-andamento|concluído|arquivado
priority: baixa|média|alta|crítica
squad: [squad-a]|[squad-b]|cross-squad|outros|n/a
scope_for_user: owner|contributor|observer|informed
---
```

**Field definitions:**
- `squad` — Which squad(s) are affected (required for ADRs/DECs)
- `scope_for_user` — Your involvement level (optional, defaults based on squad)

## Markdown Quality Standards

### Valid Callout Types

Always use Obsidian-standard callout types:

**Informational:** `[!note]`, `[!abstract]`, `[!info]`, `[!todo]`
**Positive:** `[!tip]`, `[!success]`
**Questions:** `[!help]` (NOT `[!question]`)
**Warnings:** `[!warning]`, `[!failure]`, `[!danger]`, `[!bug]`
**Other:** `[!example]`, `[!quote]`

### Formatting Checklist

When creating or editing notes, ensure:
- ✅ YAML frontmatter with required fields (`title`, `tags`, `status`, `priority`)
- ✅ Wikilinks for internal references: `[[Note Name]]`
- ✅ Valid callout types only
- ✅ Proper heading hierarchy (H1 → H2 → H3)
- ✅ Checkbox format: `- [ ]` or `- [x]`
- ✅ Tables with proper alignment

## ADR Lifecycle Process

### States and Transitions

| State | Meaning | Who Advances |
|-------|---------|-------------|
| `proposta` | Created, awaiting review | Author |
| `em-revisão` | Under discussion | ADR Review Board |
| `aceita` | Decision made, implement | Decision maker |
| `rejeitada` | Will not be implemented | Decision maker |
| `implementada` | Technically complete | Tech Lead |
| `arquivada` | Superseded or obsolete | Head of Eng |

### Mandatory Skills for ADRs

> **RULE:** When creating or reviewing any ADR, ALWAYS use these two skills in this order before saving the final file.

| Step | Skill | Purpose |
|------|-------|---------|
| 1. Architectural analysis | `engineering-skills:senior-architect` | Identify architectural patterns, enrich options with trade-offs, add NFRs, API contracts, and non-obvious risks |
| 2. Obsidian formatting | `obsidian:obsidian-markdown` | Ensure valid callout types, correct YAML frontmatter, wikilinks, and heading hierarchy |

**When `tech-stack-evaluator` is additional (not a substitute):** If the ADR involves comparing technologies or calculating TCO, also invoke `engineering-skills:tech-stack-evaluator` after `senior-architect`.

### Critical Deadline Rule

> No ADR should remain in `proposta` or `em-revisão` for more than **2 weeks** without an explicit decision.
> If exceeded, escalate or force a decision — prolonged indecision is visible to leadership.

### Overdue ADR Query

```dataview
TABLE status, file.mtime as "Last Modified"
FROM "01 - Product/ADRs"
WHERE status = "proposta" OR status = "em-revisão"
SORT file.mtime ASC
```

## Vault Write Protocol

> **Mandatory rule for all vault operations — skills and ad-hoc operations.**

Before any `Edit` or `Write` to vault files:

### Mandatory Sequence

1. **Compile draft** — Assemble all proposed content in memory (don't write yet)
2. **Show as preview** — Show each section as a markdown block in chat:

```
📝 **Draft — {Document Name}**

---
**Section: {Name 1}**
{proposed content}

---
**Section: {Name 2}**
{proposed content}
```

3. **Request approval** via `AskUserQuestion` with options:
   - "Approve all and save" → write all approved sections
   - "Adjust section X" → ask for change, update draft, show again
   - "Skip section X" → omit, continue with others

4. **Write only after explicit approval**

### Critical Rules

- ❌ NEVER call `Edit` or `Write` without displaying content and receiving approval
- ❌ NEVER cancel the entire process when user requests change in one section
- ✅ Modification → update only that section in draft → show full draft again
- ✅ Rejected section → skip → continue with others normally

### Exceptions (DO NOT apply protocol)

- Files in `.obsidian/` (plugin configurations)
- Files in `Granola/` and `Readwise/` (auto-sync, do not edit)

## Stakeholder Management and 1:1s

### Dual-Document Structure

**Stakeholder Profiles** (`05 - Stakeholders/{Category}/{Name}.md`)
- Static, durable information: role, area, interdependence, mutual expectations
- Synthesized context updated after each 1:1
- Links to 1:1 folder

**1:1 Meetings** (`07 - Meetings/Stakeholders/{Name}/`)
- Each stakeholder has their own folder
- Multiple dated files: `1-1 {Name} - YYYY-MM-DD.md`
- Preparation, notes, actions, decisions for each meeting

### Post-1:1 Ritual (15 min — critical)

1. Fill meeting notes in 1:1 file
2. Register actions in actions table
3. **Update stakeholder profile:**
   - "Current Context" section (priorities, concerns, relationship state)
   - "Last 1:1" (link and summary)
   - "Next 1:1" (date and planned topics)
   - Add row to "1:1 History" table
4. Create tasks in daily notes (if applicable)
5. Send follow-up to stakeholder (if appropriate)

### 1:1 Tone with [CTO]

1:1s with [CTO] are **informative and reporting**. You make decisions autonomously and report the path taken — not seeking approval or direction for technical decisions. The correct tone is: "I'm following X" / "I decided Y" / "I plan Z — any veto?"

Exceptions (where real alignment is needed):
- Decisions involving budget or resources outside your scope
- Political/organizational moves (e.g., scope expansion, new role)
- Items impacting other areas beyond your direct teams

## Scope and Team Context

### Direct Management Scope

You are Head of Engineering with direct responsibility for two squads:

**[SQUAD-A]** (N people)
- Responsibilities: [describe primary responsibilities]
- Skills: [describe team composition]

**[SQUAD-B]** (N people)
- Responsibilities: [describe primary responsibilities]
- Skills: [describe team composition]

### Scope Levels

| Level | Usage | Creates Tasks? |
|-------|-------|----------------|
| `owner` | Your squads are directly responsible | ✅ Yes |
| `contributor` | Your squads participate but don't own | ✅ Yes (partial) |
| `observer` | You monitor progress, no action needed | ❌ No |
| `informed` | FYI only, no involvement expected | ❌ No |

## Skills and Integrations

### A. Planning Skills (Weekly Cycle)

| Moment | Skill | Duration | Output |
|--------|-------|---------|--------|
| Monday morning | `/obsidian-weekly` | 15 min | Weekly Index |
| Every morning | `/obsidian-daily` | 10 min | Daily Note |
| End of day | `/obsidian-daily-review` | 5 min | Updated Daily Note |
| Before 1:1 | `/obsidian-1on1 {Name}` | 10 min | 1:1 prep |
| Friday afternoon | `/obsidian-weekly-review` | 20 min | Weekly Review |

### B. Engineering & Strategic Skills

| Skill | When to Use |
|-------|-------------|
| `c-level-skills:cto-advisor` | Strategic tech decisions, CTO meeting prep, DORA metrics |
| `engineering-skills:senior-architect` | ADRs, system design review, technical decisions |
| `engineering-skills:tech-stack-evaluator` | Technology evaluation, TCO analysis |
| `engineering-skills:senior-devops` | CI/CD, DORA metrics automation, observability |
| `engineering-skills:senior-qa` | QA strategy, test coverage, quality metrics |

### C. File Type Skills

| Skill | When to Use | File Type |
|-------|-------------|-----------|
| `obsidian:obsidian-markdown` | Creating or editing `.md` with Obsidian-specific syntax | `.md` |
| `obsidian:obsidian-bases` | Working with database views | `.base` |
| `obsidian:json-canvas` | Creating visual canvas diagrams | `.canvas` |

## Git Workflow

The vault uses obsidian-git for automatic versioning:
- Auto-commits every 60 minutes
- Commit message format: `vault backup: YYYY-MM-DD HH:mm:ss`
- Main branch: `main`

## Content Language and Context

- **Primary language:** Portuguese (Brazil) — adapt to your language
- **Work context:** Technology leadership role
- **Focus areas:** Product development, team management, process improvement, AI/productivity adoption

When creating or editing content:
- Write in your primary language unless explicitly instructed otherwise
- Use formal but accessible business tone
- Maintain consistency with existing terminology
