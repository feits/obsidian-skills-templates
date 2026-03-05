# Tool Decisions: Why This Stack

## The Four Tools and Their Roles

### 1. Readwise/Reader — External Knowledge Capture

**Role:** Filter what the world produces before it enters your system.

**Why Readwise:**
- Single inbox for all reading: articles, newsletters, PDFs, ebooks, YouTube, Twitter/X
- Highlights sync automatically to Obsidian vault
- Creates a pipeline: reading → highlight → vault → context for decisions
- Reader's AI features help prioritize what to read

**Rule:** Content in `Readwise/` is read-only in the vault. Auto-synced, never edit manually.

**Alternative considered:** Notion Web Clipper — rejected because it requires manual curation and doesn't integrate well with Obsidian.

### 2. Obsidian — Central Knowledge Base

**Role:** The vault where all processed knowledge lives.

**Why Obsidian:**
- Local-first (your data, your machine, not a server)
- Plain Markdown files — future-proof, portable, version-controllable
- Bidirectional wikilinks create a knowledge graph
- Plugin ecosystem (Git, Dataview, Granola sync, Tasks, Templater)
- Free for personal use

**Key plugins:**
- `obsidian-git`: Hourly auto-commits — the vault is a Git repo
- `granola-sync`: Auto-imports Granola meeting summaries
- `dataview`: SQL-like queries inside notes (ADR status dashboards, OKR tracking)
- `obsidian-tasks`: Task management with checkbox syntax

**Alternative considered:** Notion — rejected because it's cloud-only, proprietary format, and doesn't support Git versioning.

### 3. Granola — Meeting Intelligence

**Role:** Transcribe meetings and generate structured summaries.

**Why Granola:**
- Automatic transcription — no manual note-taking during meetings
- Generates summaries with key decisions and action items
- `granola-sync` plugin pushes summaries directly to vault
- Keeps full transcripts separate from processed notes (transcript clutter stays in Granola)

**Rule:** Granola summaries are raw material — they get processed and classified, not copied wholesale into the vault.

**Alternative considered:** Manual meeting notes in Notion — rejected because requires context switching and produces inconsistent structure.

### 4. Claude Code — AI Processing Layer

**Role:** Process documentation, decisions, and planning with AI.

**Why Claude Code (not just Claude.ai):**
- Skills system: structured instructions that load context and enforce workflows
- File system access: reads and writes vault files directly
- Vault Write Protocol: shows draft before writing — maintains human oversight
- Persistent memory: learns preferences across sessions

**Why Claude Code and NOT Cursor:**
- Cursor = IDE for code (implementation, code review, pair programming)
- Claude Code = Knowledge work (documentation, decisions, planning, strategic thinking)
- Clear separation prevents context bleed between coding and thinking

**Boundary rule:** "I don't use Claude Code to write code, and I don't use Cursor to make strategic decisions."

## The Pipeline

```
External world
    ↓
Readwise/Reader (capture + highlight)
    ↓ auto-sync
Obsidian vault (Readwise/ folder — read-only)
    ↓ processed by Claude Code
Strategic knowledge (ADRs, DECs, OKRs)

Meetings (Granola)
    ↓ auto-sync (granola-sync plugin)
Obsidian vault (Granola/ folder)
    ↓ processed within 24h
Meeting notes, stakeholder updates, daily tasks

Code (Cursor)
    ↓
Implementation (separate from knowledge work)
```

## What This Stack Does NOT Include

- **Notion:** Too cloud-dependent, no Git versioning
- **Linear/Jira for personal tasks:** Overkill for personal PKM
- **Roam Research:** Expensive, less plugin ecosystem
- **Logseq:** Considered, but Obsidian has more mature plugin ecosystem
- **Mem.ai:** AI-first but loses the structured hierarchy benefits
