# Obsidian File Type Skills

These skills handle Obsidian-specific file formats: Markdown, Bases, and Canvas.

## Source

Part of the obsidian-skills marketplace package. Install via:

```bash
claude skills install obsidian-skills
```

## Skills

| Skill | Invoke | File Type | When to Use |
|-------|--------|-----------|-------------|
| `obsidian-markdown` | `obsidian:obsidian-markdown` | `.md` | Any time you create or edit vault notes |
| `obsidian-bases` | `obsidian:obsidian-bases` | `.base` | Creating database views for ADRs, metrics |
| `json-canvas` | `obsidian:json-canvas` | `.canvas` | Creating mind maps and visual diagrams |

## obsidian-markdown (Most Used)

This is the most critical skill in the system. It ensures all vault notes have:

- ✅ Valid YAML frontmatter (`title`, `tags`, `status`, `priority`)
- ✅ Correct wikilinks: `[[Note Name]]` not `[Note](path.md)`
- ✅ Valid callout types (see list below)
- ✅ Proper heading hierarchy (H1 → H2 → H3)
- ✅ Portuguese text with correct accents

### Valid Callout Types

| Type | Use For |
|------|---------|
| `[!note]` | General notes |
| `[!info]` | Additional information |
| `[!tip]` | Best practices |
| `[!warning]` | Important warnings |
| `[!danger]` | Critical blockers |
| `[!success]` | Wins and successes |
| `[!todo]` | Action items |
| `[!example]` | Examples |
| `[!quote]` | Quotations |
| `[!help]` | Questions (NOT `[!question]`) |
| `[!abstract]` | Summaries |
| `[!bug]` | Technical issues |
| `[!failure]` | Failures |

**Never use:** `[!question]` — use `[!help]` instead.

## Vault Write Protocol

Before any `Edit` or `Write` to vault files, the full protocol requires:

1. **Compile draft** in memory
2. **Show preview** section by section in chat
3. **Request approval** via AskUserQuestion
4. **Write only after explicit approval**

This ensures every word in the vault passes through your eyes before being saved.
