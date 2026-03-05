# Examples

Concrete examples of the system in action.

## Files

| File | What It Shows |
|------|--------------|
| `three-tier-planning.md` | The three-layer planning hierarchy with a real-world scenario |
| `adr-lifecycle.md` | Complete ADR lifecycle with states, transitions, and Dataview query |
| `stakeholder-system.md` | Dual-document stakeholder management system |

## Key Patterns

### The Golden Rule of Single Source of Truth

```markdown
✅ CORRECT — task lives only in the Daily Note:
  ADR → "Ações agendadas: [[2026-02-10#ADR review]]"
  Daily Note → "- [ ] Review ADR with stakeholders (2h)"

❌ WRONG — task duplicated in multiple places:
  ADR → "- [ ] Review with stakeholders by Feb 10"
  Weekly Index → "- [ ] Review ADR"
  Daily Note → "- [ ] Review ADR"
```

### Vault Write Protocol (Every time)

```
1. Compile full draft in memory
2. Show each section as preview in chat
3. Ask for explicit approval
4. Write ONLY after approval
```

Never skip this protocol — it ensures you read every word before it enters the vault.
