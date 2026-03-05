---
name: obsidian-daily-review
description: End-of-day review assistant that analyzes task completion, captures highlights and learnings, updates daily notes with accomplishments, and prepares next steps for tomorrow in Portuguese
---

# Daily Review Skill

## When to Use This Skill

Use this skill:
- At the end of your workday
- When you want to review what you accomplished
- To capture highlights and learnings while fresh
- To prepare tomorrow's priorities
- To track metrics on task completion

**User trigger:** `/daily-review`

## How It Works

This skill operates in **4 phases**:

1. **Analysis** (Automated) - Reads today's daily note, calculates metrics, and discovers Granola meetings
2. **Granola Triage** (Interactive) - Classifies meetings, extracts actions, confirms with user
3. **Review Questions** (Interactive) - Asks about accomplishments, blockers, learnings (informed by tasks + meeting actions)
4. **Update & Files** (Automated) - Creates vault files + updates daily note with everything

### Expected Outcome

An updated daily note with:
- ✅ "Trabalho Realizado" section filled (including processed meetings)
- ✅ "Destaques do Dia" captured
- ✅ "Reflexões" with learnings
- ✅ "Próximos Passos" prioritized for tomorrow (tasks + meeting actions)
- ✅ Metrics on completion rate
- ✅ Reuniões do Granola classificadas e processadas no vault
- ✅ Ações de reuniões incluídas nas prioridades de amanhã

---

## Phase 1: Analysis

**Goal:** Understand what was planned vs what was done, and discover today's meetings

### Read Today's Daily Note

**Path:** `/Certisign/08 - Diário/{YYYY-MM-DD}.md` (today)

**Extract:**
- Total planned tasks (checkboxes in "Tarefas do Dia")
- Completed tasks (`- [x]`)
- Pending tasks (`- [ ]`)
- Priority breakdown (🔴 Critical, 🟡 Important, 🟢 Optional)
- Planned time estimates

**Calculate Metrics:**
```typescript
const metrics = {
  total_planned: number,
  completed: number,
  pending: number,
  completion_rate: (completed / total_planned) * 100,
  critical_completed: number,
  critical_total: number,
  estimated_time: string,
  // Compare with user's available time from "Contexto do Planejamento"
};
```

### Present Summary

```
Fim do dia! Vamos fazer um review?

📊 Resumo de Hoje ({DD/MM/YYYY}):

Tarefas planejadas: {N}
✅ Concluídas: {X} ({%}%)
⏳ Pendentes: {Y}

🔴 Críticas concluídas: {A}/{B} ({%}%)
🟡 Importantes concluídas: {C}/{D} ({%}%)

Tempo estimado: {H}h
```

### Check Granola Folder

Use `Glob` to list `Granola/{YYYY-MM-DD}/*.md` (today's date).

For each file found, read its contents.

Append to the summary:
```
📋 Reuniões encontradas no Granola: {N}
1. "{Título}" — {hora de início} ({duração estimada} min)
2. "{Título}" — {hora de início}
→ Serão classificadas na Fase 2 antes das perguntas de review
```

If the folder doesn't exist or is empty:
```
📋 Nenhuma reunião no Granola hoje ✅
```
Skip Phase 2 entirely and proceed directly to Phase 3 (Review Questions).

---

## Phase 2: Granola Triage

**Goal:** Classify meetings, extract actions/decisions, and incorporate them into the review context before prioritization questions.

> Skip this phase entirely if `Granola/{date}/` is empty or doesn't exist.

### Step 1 — Verify meetings

Meetings were already read in Phase 1. Proceed with classification.

### Step 2 — Classify automatically

Classification logic based on content signals:

| Signal | Classification |
|--------|---------------|
| Title mentions person name + "1:1" / "check-in" / "feedback" | 1:1 Stakeholder |
| Technical product content + internal participants only | Reunião de Squad |
| External participants, company name, partnership, portfolio | Parceiro/Fornecedor |
| No actions expected from user's teams, information only | Informacional |
| OKRs, budget, roadmap, strategic alignment | Alinhamento Estratégico |

### Step 3 — Show proposal and request approval

```
📋 Reuniões do Granola — classificação proposta:

1. "{Título}" — {HH:MM} a {HH:MM} ({duração} min)
   → {Classificação proposta}
   → Destino: {caminho do arquivo a criar}
   → Ações identificadas: {N}

2. "{Título}" — {HH:MM} a {HH:MM}
   → {Classificação}
   → Destino: {caminho}
   → Ações identificadas: {N}

Confirmar tudo / Ajustar alguma classificação?
```

Use `AskUserQuestion` with options:
- "Confirmar todas e processar" → proceed to create all files
- "Ajustar classificação de {meeting X}" → ask for new classification, update proposal
- "Marcar como informacional" → skip file creation for that meeting
- "Processar depois" → register task in "Próximos Passos" of daily note

### Step 3b — Extract and present meeting actions

After classification is confirmed, for each meeting with identified actions:

```
📌 Ações geradas pelas reuniões de hoje:

De "{Título 1}":
  - [ ] {Ação 1} — {Responsável/contexto}
  - [ ] {Ação 2} — {Responsável/contexto}

De "{Título 2}":
  - [ ] {Ação 3} — {Responsável/contexto}

→ Essas ações entrarão nos "Próximos Passos" da daily note.
  Você pode priorizá-las na Fase 3 (Review Questions, Question 6).
```

This ensures that in Phase 3 (Question 6 — Tomorrow's Priorities), the user has full visibility of meeting actions when deciding what's critical for tomorrow.

### Step 4 — Create vault files (following Vault Write Protocol)

**Per meeting type:**

**Reunião de Squad:**
- File: `Certisign/07 - Reuniões/{Squad}/YYYY-MM-DD {Título}.md`
- Required YAML: `title`, `tags`, `date`, `squad`, `scope_for_user`, `status: realizado`
- Sections: Informações, Contexto, Principais Tópicos, Decisões (table), Ações (table), Próximos Passos, Links Relacionados (with Granola link)

**Parceiro/Fornecedor:**
- If new stakeholder: create `Certisign/05 - Stakeholders/Negócio/{Empresa}.md`
- Meeting file: `Certisign/07 - Reuniões/Stakeholders/{Empresa}/Reunião {Empresa} - YYYY-MM-DD.md`
- Meeting YAML: `title`, `date`, `person`, `tags`, `scope_for_user: contributor`, `squad`

**1:1 Stakeholder:**
- File: `Certisign/07 - Reuniões/Stakeholders/{Nome}/1-1 {Nome} - YYYY-MM-DD.md`
- Use Template 1-1 Stakeholder.md structure
- Update profile in `05 - Stakeholders/` (sections "Contexto Atualizado" and "Último 1:1")

**Alinhamento Estratégico:**
- Update relevant strategic document (OKR, ADR, DEC) or
- Create note in `07 - Reuniões/Liderança/YYYY-MM-DD {Título}.md`

**Informacional:**
- No file created
- Register in daily note: `- Reunião informacional: "{Título}" — sem ações`

### Step 5 — Update "Trabalho Realizado" in daily note

Add sub-section with links to created files:
```markdown
### Reuniões Processadas

- [[YYYY-MM-DD {Título da Reunião}]] — Squad Identificação
- [[Reunião {Empresa} - YYYY-MM-DD]] → [[{Empresa}]] — Novo stakeholder criado
```

### Step 6 — Phase 2 summary

```
✅ Granola processado!

{N} reuniões → {N_vault} arquivos criados no vault

{lista dos arquivos criados com wikilinks}
```

---

## Phase 3: Review Questions

**Goal:** Capture context, accomplishments, and learnings (now with full context from tasks + meeting actions)

### Question Sequence

Use `AskUserQuestion` tool:

#### Question 1: Additional Accomplishments

```
O que você conseguiu realizar além do planejado?

Exemplos:
- Reuniões não agendadas
- Tarefas que surgiram durante o dia
- Ajuda que você deu a outras pessoas
- Aprendizados ou insights inesperados
```

#### Question 2: Pending Tasks Status

```
Das {Y} tarefas pendentes:

[List of pending tasks]

Para cada uma:
- Foi concluída mas não marcada? ✅
- Continua pendente para amanhã? ⏭️
- Não é mais relevante? 🗑️
- Precisa ser delegada? 👥
```

**Action:** Update checkboxes based on user feedback

#### Question 3: Blockers and Impediments

```
Houve algum bloqueio ou impedimento hoje?

Exemplos:
- Tarefas que esperavam informação de outros
- Problemas técnicos
- Falta de tempo ou recursos
- Mudanças de prioridade
```

#### Question 4: Highlights of the Day

```
Quais foram os principais destaques do dia?

Pense em:
- Maior realização
- Melhor momento
- Decisão importante tomada
- Problema complexo resolvido
- Feedback positivo recebido
```

#### Question 5: Learnings and Reflections

```
O que você aprendeu hoje?

Pode incluir:
- Técnicas ou ferramentas novas
- Insights sobre pessoas ou processos
- Coisas que funcionaram bem
- Coisas que não funcionaram e por quê
- Padrões que você notou
```

#### Question 6: Tomorrow's Priorities

```
Das tarefas pendentes e ações das reuniões de hoje, quais são CRÍTICAS para amanhã?

Tarefas carry-over:
  - [ ] {Tarefa pendente 1}
  - [ ] {Tarefa pendente 2}

Ações das reuniões:
  - [ ] {Ação de reunião 1} — de "{Título da reunião}"
  - [ ] {Ação de reunião 2} — de "{Título da reunião}"

Também considere:
- Há novos itens urgentes?
- Alguma tarefa pode esperar?
- Há dependências a resolver primeiro?
```

> If Phase 2 was skipped (no Granola meetings), show only the carry-over tasks section.

---

## Phase 4: Update & Preparation

> [!warning] Vault Write Protocol Obrigatório
> Antes de qualquer `Edit` ou `Write`: compilar rascunho completo de todas as seções, exibir como preview no chat e aguardar aprovação. Ver **Vault Write Protocol** no CLAUDE.md para o protocolo completo. Uma seção rejeitada ou ajustada NÃO cancela as demais — atualizar só aquela e mostrar rascunho novamente.

**Goal:** Update daily note with review information, meeting actions, and prepare tomorrow

### Update Today's Daily Note

Use `Edit` tool to update sections:

#### Section: "Destaques do Dia"

Fill with user's highlights (Question 4):

```markdown
## Destaques do Dia

- {Highlight 1}
- {Highlight 2}
- {Highlight 3}
```

#### Section: "Trabalho Realizado"

Combine:
- Completed tasks (with checkmarks)
- Additional accomplishments (Question 1)
- Processed Granola meetings (from Phase 2)

```markdown
## Trabalho Realizado

### Tarefas Planejadas Concluídas

- [x] {Task 1} (concluída)
- [x] {Task 2} (concluída)

### Trabalho Adicional

- {Additional work 1}
- {Additional work 2}

### Reuniões Processadas

- [[{Arquivo de reunião}]] — {Squad/contexto}
- [[{Arquivo de reunião 2}]] → [[{Stakeholder}]] — Novo stakeholder criado

**Total de tarefas:** {X} planejadas + {Y} adicionais = {X+Y} realizadas
```

#### Section: "Próximos Passos"

Move pending tasks and meeting actions here with prioritization:

```markdown
## Próximos Passos

### 🔴 Crítico para Amanhã

- [ ] {Critical pending task 1}
  > [!danger] Bloqueio: {if any}
- [ ] {Critical pending task 2}
- [ ] {Critical meeting action} — de "[[{Arquivo de reunião}]]"

### 🟡 Importante (Esta Semana)

- [ ] {Important pending task 1}
- [ ] {Meeting action 2} — de "[[{Arquivo de reunião}]]"

### 🟢 Quando Possível

- [ ] {Optional task 1}

### 🗑️ Cancelado/Não Mais Relevante

- ~~{Task that's no longer needed}~~ - {Reason}
```

#### Section: "Reflexões"

Fill with learnings (Question 5):

```markdown
## Reflexões

### Aprendizados

- {Learning 1}
- {Learning 2}

### O que funcionou bem

- {What worked}

### O que pode melhorar

- {What to improve}

### Bloqueios Identificados

- {Blocker 1} - {How to address}
```

#### Add Metrics Section (at end)

```markdown
---

## Métricas do Dia

| Métrica | Valor |
|---------|-------|
| Tarefas planejadas | {N} |
| Tarefas concluídas | {X} ({%}%) |
| Críticas concluídas | {A}/{B} ({%}%) |
| Trabalho adicional | {Y} itens |
| Reuniões processadas | {Z} |
| Tempo estimado | {H}h |

**Próximo dia:** [[{YYYY-MM-DD+1}]]
```

### Suggest Tomorrow's Planning

```
✅ Review completo!

📝 Daily note atualizada: [[{YYYY-MM-DD}]]

📊 Métricas:
- Taxa de conclusão: {X/N}%
- Críticas cumpridas: {A/B}%
- Trabalho adicional: +{Y} itens
- Reuniões processadas: {Z}

🎯 Próximos passos:
- {C} tarefas críticas para amanhã
- {D} importantes para a semana
- {E} opcionais quando possível

---

Quer que eu ajude a planejar amanhã agora?

[Se sim, oferecer trigger `/daily`]
```

### Optional: Update Source Documents

If user updated task status during review, offer to update source documents:

```
Vi que algumas tarefas foram concluídas. Quer que eu:
1) Marque como concluídas nos documentos originais
2) Deixe apenas atualizado na daily note

Atualizar documentos fonte? (S/n)
```

If yes, use `Edit` to mark checkboxes in source documents as `- [x]`

---

## Edge Cases & Error Handling

### Edge Case 1: Daily Note Doesn't Exist

**Response:**
```
❌ Não encontrei daily note para hoje.

Quer que eu:
1) Crie uma agora com o que você realizou
2) Execute /daily para criar o plano de hoje primeiro
3) Ignore e apenas registre as reflexões
```

### Edge Case 2: No Tasks Were Planned

**Response:**
```
Não havia tarefas planejadas para hoje.

Vamos registrar o que você fez de forma livre?

Posso criar as seções:
- Trabalho Realizado (o que você fez)
- Destaques do Dia
- Reflexões
```

### Edge Case 3: 100% Completion Rate

**Celebration:**
```
🎉 Parabéns! Você concluiu TODAS as tarefas planejadas!

{X}/{X} tarefas completas (100%)

Isso é excelente! Continue assim. 🚀
```

### Edge Case 4: Low Completion Rate (<40%)

**Supportive feedback:**
```
Vi que só {X}% das tarefas foram concluídas.

Isso pode acontecer por vários motivos:
- Estimativas muito otimistas
- Imprevistos que consumiram tempo
- Tarefas mais complexas que o previsto

Quer ajustar o planejamento para amanhã considerando isso?
```

### Edge Case 5: Many Blockers Identified

**Actionable follow-up:**
```
Você mencionou {N} bloqueios hoje.

Quer que eu:
1) Crie tasks de follow-up para resolver cada bloqueio
2) Adicione aos próximos passos com callouts [!warning]
3) Sugira delegações ou escalações
```

---

## Tools Used

- **Read** - Read today's daily note
- **Glob** - Discover meetings in `Granola/{date}/`
- **Edit** - Update sections of daily note
- **Write** - Create new meeting and stakeholder files in vault
- **AskUserQuestion** - Interactive review questions and Granola triage approval
- **Skill** - Optionally trigger `/daily` for tomorrow

---

## Language and Formatting

### Language
- **Primary language:** Portuguese (Brazil)
- **Tone:** Supportive, celebratory for wins, constructive for challenges

### Formatting
- **Date format:** `DD/MM/YYYY (dia-da-semana)`
- **Checkboxes:** `- [x]` for completed, `- [ ]` for pending
- **Strikethrough:** `~~text~~` for cancelled tasks
- **Callouts:** Use `[!danger]` for critical blockers, `[!warning]` for impediments

---

## Usage Examples

### Example 1: Successful Day

**User:** `/daily-review`

**Skill:**
1. Finds 5 planned tasks, 5 completed (100%)
2. Checks Granola — finds 1 meeting, classifies as Squad, creates file
3. Asks about additional work → user mentions 2 more items
4. Captures highlights and learnings
5. Updates daily note with 7 total accomplishments + meeting processed

**Result:** Complete review with celebration

### Example 2: Partial Completion

**User:** `/daily-review`

**Skill:**
1. Finds 6 planned, 4 completed (67%)
2. Checks Granola — finds 2 meetings (1 Squad, 1 Parceiro)
3. Extracts 4 meeting actions, presents to user
4. Asks about 2 pending → 1 still needed, 1 no longer relevant
5. Moves critical pending + 2 meeting actions to tomorrow
6. Updates note with metrics and next steps

**Result:** Clear understanding of what carries over, meeting actions captured

### Example 3: Chaotic Day

**User:** `/daily-review`

**Skill:**
1. Finds 4 planned, 1 completed (25%)
2. Checks Granola — no meetings found
3. User explains: production incident took whole day
4. Captures incident work as accomplishment
5. Re-prioritizes all pending tasks
6. Suggests realistic plan for tomorrow

**Result:** Acknowledgment of reactive work, adjusted priorities

---

## Integration with Other Skills

This skill integrates with:

- **`/daily`** - Suggests running it for tomorrow's planning
- **`/weekly`** - Review data feeds into weekly metrics
- **`/weekly-review`** - Weekly review aggregates all daily reviews

---

## Notes for Skill Executor

**IMPORTANT INSTRUCTIONS:**

1. **Be supportive and non-judgmental** - Low completion rates are learning opportunities, not failures
2. **Capture context, not just checkboxes** - The "why" behind completion/incompletion matters
3. **Celebrate wins** - Acknowledge accomplishments, especially 100% completion
4. **Be realistic about tomorrow** - Don't just move all pending to tomorrow if there were systemic issues
5. **Preserve existing content** - Don't overwrite manually added notes in sections
6. **Use Edit, not Write** - Always preserve the daily note structure (except when creating new meeting files)
7. **Offer actionable next steps** - Don't just report, help user prepare for tomorrow
8. **Track patterns** - If user consistently mentions same blockers, point it out
9. **Keep it brief** - End-of-day reviews should be 5-10min, not exhausting
10. **Always end with encouragement** - Even on tough days
11. **Processar Granola sempre** — Verificar pasta `Granola/{date}/` em toda execução. Mesmo que não haja reuniões, confirmar ao usuário ("Nenhuma reunião no Granola hoje ✅").
12. **Classificação automática, aprovação obrigatória** — Nunca criar arquivos no vault sem mostrar a proposta ao usuário primeiro. Usar a pergunta de classificação mesmo quando a proposta parecer óbvia.
13. **Novo stakeholder = criar perfil** — Toda vez que uma reunião com empresa/pessoa nova for processada, verificar se existe perfil em `05 - Stakeholders/`. Se não existir, criar o perfil junto com a nota de reunião.
14. **Link para Granola sempre** — Todo arquivo criado a partir de uma reunião Granola DEVE ter wikilink para o arquivo original: `[[Granola/{date}/{filename}]]`.

**Success criteria:**
- Daily note has complete review information
- User has clarity on what was accomplished
- Tomorrow's priorities are clear (tasks + meeting actions combined)
- Learnings are captured while fresh
- Granola meetings are classified and processed
- User feels closure on the day
