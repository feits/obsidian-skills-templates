---
name: obsidian-daily
description: Daily planning assistant that aggregates pending tasks from across the Obsidian vault, asks clarifying questions about priorities and context, enriches task descriptions with wikilinks and structure, and creates/updates daily notes and source documents in Portuguese
---

# Daily Planning Skill

## When to Use This Skill

Use this skill when:
- Starting your day and need to plan what to work on
- You have many pending tasks across different documents
- You want a structured daily plan with priorities
- You need to consolidate checkboxes, action items, and strategic tasks

**User trigger:** `/daily`

## How It Works

This skill operates in **4 phases**:

1. **Discovery & Aggregation** (Automated) - Scans vault for pending items
2. **Triage & Prioritization** (Interactive) - Asks questions to understand context
3. **Context Enrichment** (Interactive) - Adds wikilinks, sub-tasks, estimates
4. **Note Creation & Updates** (Automated with confirmation) - Creates daily note and updates sources

### Expected Outcome

A structured daily note (`/Certisign/08 - Diário/{YYYY-MM-DD}.md`) with:
- ✅ Prioritized tasks (Critical 🔴, Important 🟡, Optional 🟢)
- ✅ Wikilinks to relevant documents and people
- ✅ Time estimates
- ✅ Contextual callouts (warnings, dependencies, etc)
- ✅ Sub-tasks for complex items
- ✅ Links to source documents

---

## Phase 1: Discovery & Aggregation

**Goal:** Collect all pending items from across the vault

### Task Sources

Scan the following locations:

#### 1. Yesterday's Daily Note
- **Path:** `/Certisign/08 - Diário/{YYYY-MM-DD-1}.md`
- **Extract:** Unchecked checkboxes from sections:
  - "Tarefas do Dia"
  - "Próximos Passos"
- **Pattern:** `- [ ] [task description]`

#### 2. Recent Meeting Notes (Last 7 days)
- **Path:** `/Certisign/07 - Reuniões/**/*.md`
- **Filter:** Files with `file.mtime` in last 7 days
- **Extract:** Action tables with format:
  ```
  | Ação | Responsável | Prazo |
  |------|-------------|-------|
  | [action] | [name] | [date/period] |
  ```
- **Filter deadlines:** "Esta semana", "Semana N", or specific dates within next 7 days

#### 3. High Priority Documents
- **Path:** `/Certisign/**/*.md`
- **Filter:** YAML frontmatter with `priority: crítica` OR `priority: alta`
- **Extract:**
  - Unchecked checkboxes
  - Document title for context

#### 4. In-Progress Documents
- **Path:** `/Certisign/**/*.md`
- **Filter:** YAML frontmatter with `status: proposta` OR `status: em-andamento`
- **Extract:**
  - Unchecked checkboxes
  - Callouts with pending items
  - Special focus on ADRs awaiting decisions

#### 5. Strategic Documents
- **Path:** `/Certisign/10 - Estratégia/**/*.md`
- **Extract:**
  - Unchecked checkboxes from OKRs
  - Strategic initiatives

#### 6. Current Weekly Index
- **Path:** `/Certisign/00 - Dashboard/Índice Rápido - Semana *.md`
- **Pattern:** Find file containing current date in week range
- **Extract:** Checkboxes marked for "this week" or specific day

### Data Structure

For each pending item collected, store:

```typescript
interface PendingItem {
  type: 'checkbox' | 'action-table' | 'yaml-status';
  source: string; // Full file path
  sourceTitle: string; // Document [[wikilink]] title
  description: string; // Task text
  responsible?: string; // From action tables
  deadline?: string; // From action tables or context
  priority?: 'crítica' | 'alta' | 'média' | 'baixa'; // From YAML
  status?: string; // From YAML
  context?: string; // Section heading or surrounding text
  linkedDocs?: string[]; // Existing wikilinks in task
}
```

### Message to User (Portuguese)

After discovery phase, present:

```
Olá! Vou ajudar você a planejar o dia de hoje ({dia-da-semana}, {DD/MM/YYYY}).

Analisando o vault...

✅ Análise completa!

Encontrei:
- {N} tarefas pendentes de ontem
- {N} ações de reuniões recentes (últimos 7 dias)
- {N} documentos de prioridade CRÍTICA ou ALTA
- {N} documentos com status em análise (proposta/em-andamento)
- {N} itens estratégicos

Total: {N} itens mapeados

Vamos priorizar juntos?
```

---

## Phase 2: Triage & Prioritization

**Goal:** Understand day context and prioritize items through conversation

### Question Sequence

Use `AskUserQuestion` tool for interactive questions:

#### Question 1: Day Context

```
Antes de priorizarmos, me conte sobre hoje:
- Há reuniões importantes ou prazos críticos?
- Quanto tempo você tem para trabalho focado? (horas)
- Alguma área específica que quer focar? (Pessoas, Produto, Processos, etc)
```

#### Question 2: Critical Items (if N > 0)

```
Identifiquei {N} itens de PRIORIDADE CRÍTICA:

[List with source and description]

- Algum destes pode ser delegado ou adiado?
- Há dependências ou bloqueios?
- Qual a ordem de prioridade?
```

#### Question 3: Meeting Actions (if N > 0)

```
Há {N} ações pendentes de reuniões recentes:

[Grouped by meeting/source document]

- Quais você pode fazer hoje?
- Alguma precisa ser re-agendada ou delegada?
- Alguma precisa de mais informação?
```

#### Question 4: Documents Awaiting Decision

```
Há {N} documentos aguardando decisão ou análise:

[List of ADRs and Decisions with status]

- Algum bloqueia outras pessoas?
- Quer avançar algum hoje?
- Precisa de informação adicional?
```

#### Question 5: Break Down Complex Tasks

```
Vi algumas tarefas que parecem complexas:

[List of tasks with long or ambiguous descriptions]

Para cada uma:
- Quer quebrar em passos menores?
- Quanto tempo você estima que levaria?
- Há dependências que precisamos mapear?
```

#### Question 6: Plan Validation

```
Baseado no que conversamos, aqui está minha sugestão:

🔴 MANHÃ (até 12h):
[2-3 most critical/important items with estimated time]

🟡 TARDE (13h-17h):
[2-4 important items with estimated time]

🟢 SE DER TEMPO:
[Optional/low priority items]

Total estimado: {X}h (disponível: {Y}h)

Isso faz sentido? Quer ajustar algo?
```

### Automatic Prioritization Algorithm

**Critical (🔴):**
- `priority: crítica` in YAML
- Deadlines for today
- Blockers identified by user
- Production incidents

**Important (🟡):**
- `priority: alta` in YAML
- `status: em-andamento` with recent progress
- Meeting actions with "this week" deadline
- Uncompleted tasks from yesterday

**Optional (🟢):**
- `priority: média` or `priority: baixa`
- Strategic items without urgent deadline
- Tasks that can be delegated

**Scoring Formula:**
```
Score =
  (priority_crítica ? 100 : 0) +
  (priority_alta ? 50 : 0) +
  (status_proposta ? 30 : 0) +
  (deadline_hoje ? 80 : 0) +
  (deadline_esta_semana ? 40 : 0) +
  (mentioned_yesterday ? 20 : 0) +
  (blocker_flag ? 90 : 0)

Sort by score DESC
Top 5 = Critical
Next 10 = Important
Rest = Optional
```

---

## Phase 3: Context Enrichment

**Goal:** Enrich each selected task with additional context

### Enrichment Steps

For each task in the final plan:

#### 1. Add Wikilinks

Detect mentions of:
- **People:** Capitalized names (e.g., "Helena Souza")
- **Documents:** "ADR-XXX", "DEC-XXX", squad names, project names
- **Patterns:**
  - "Falar com Helena" → "Falar com [[Helena Souza]]"
  - "Análise Yuno" → "Análise [[ADR-002 Plataforma de Pagamentos Yuno]]"
  - "Squad Identificação" → "[[Squad Identificação]]"

**Cross-reference:** Check if `[[Name]]` exists in vault before creating link

#### 2. Add Relevant Callouts

Use **ONLY valid Obsidian callout types**:

- **Blockers:** `> [!warning] Bloqueio: [description]`
- **Critical:** `> [!danger] Atenção: [reason]`
- **Dependencies:** `> [!info] Dependências: [[Doc1]], [[Doc2]]`
- **Follow-ups:** `> [!todo] Follow-up: [needed action]`

**Valid callout types:** `note`, `abstract`, `info`, `todo`, `tip`, `success`, `help`, `warning`, `failure`, `danger`, `bug`, `example`, `quote`

**NEVER use:** `[!question]` (use `[!help]` instead)

#### 3. Create Sub-tasks for Complex Items

For tasks broken down in Phase 2:

```markdown
- [ ] Preparar onboarding Cristina e Leonardo (3h)
  - [ ] Contatar RH sobre acessos (30min)
  - [ ] Preparar documentação técnica (1h)
  - [ ] Agendar sessões Semana 1 (30min)
  - [ ] Revisar template 1:1 (30min)
```

#### 4. Add Time Estimates

Based on user input from Phase 2:

- Format: `- [ ] [Task] (Xh)` or `(Xmin)`
- **Heuristic (if user doesn't provide):**
  - Simple (1 line, clear): 15-30min
  - Medium (medium description, some steps): 1-2h
  - Complex (multiple steps, coordination): 2-4h
  - Strategic (deep analysis, decisions): 4-8h

**User override > heuristic**

#### 5. Create References Section

For each task, add links to related documents:

```markdown
**Referências:** [[Doc1]], [[Doc2]], [[Meeting Note]]
```

### Preview Before Writing

> [!warning] Vault Write Protocol Obrigatório
> Antes de qualquer `Write` ou `Edit`: compilar rascunho completo, exibir como preview no chat e aguardar aprovação. Ver **Vault Write Protocol** no CLAUDE.md para o protocolo completo. Se o usuário pedir "ajustar seção X", atualizar só aquela seção no rascunho e mostrar novamente — NÃO cancelar o processo.

Show user the complete formatted markdown, section by section:

```
📝 **Rascunho — Diário {YYYY-MM-DD}**

---
**Seção: Contexto do Planejamento**
{conteúdo proposto}

---
**Seção: Tarefas do Dia**
{conteúdo proposto}

---
**Seção: Links Relacionados**
{conteúdo proposto}

---

Opções:
- Aprovar tudo e salvar
- Ajustar seção [nome]
- Pular seção [nome]
```

---

## Phase 4: Note Creation & Updates

**Goal:** Create daily note and update source documents

### Action 1: Create/Update Daily Note

**Path:** `/Users/guilherme.feitosa/Documents/obsidian/Certisign/08 - Diário/{YYYY-MM-DD}.md`

#### Check if File Exists

- **If doesn't exist:** Create with full template
- **If exists:** Ask user:
  ```
  Já existe um diário para hoje. Como proceder?
  1) Adicionar às seções existentes (merge)
  2) Substituir completamente
  3) Criar nova seção "Planejamento Revisado - {HH:mm}"
  ```

#### Daily Note Template

```markdown
---
title: Diário - {YYYY-MM-DD}
tags:
  - diário
  - certisign
date: {YYYY-MM-DD}
---

# Diário - {DD/MM/YYYY} ({dia-da-semana})

## Destaques do Dia

[Section to fill throughout the day with highlights]

---

## Contexto do Planejamento

**Tempo disponível:** {X}h focado
**Foco principal:** {área mencionada pelo usuário}
**Reuniões/Compromissos:** {contexto fornecido}

---

## Tarefas do Dia

### 🔴 Críticas - Manhã

{Critical tasks enriched with wikilinks, sub-tasks, callouts}

**Estimativa total:** {X}h

### 🟡 Importantes - Tarde

{Important tasks enriched}

**Estimativa total:** {Y}h

### 🟢 Se der tempo

{Optional tasks}

---

## Próximos Passos

{Items postponed to another day, with justification}

---

## Links Relacionados

### Documentos de Referência
{List of wikilinks to all docs mentioned in tasks}

### Daily Notes
- [[{YYYY-MM-DD-1}]] - Ontem
- [[{YYYY-MM-DD+1}]] - Amanhã

---

## Trabalho Realizado

[Section to fill at end of day]

---

## Reflexões

[Section for notes and learnings of the day]
```

### Action 2: Update Source Documents (OPTIONAL)

**Ask user:**
```
Quer que eu atualize o status das tarefas nos documentos originais?

Isso fará:
- Marcar tarefas como em andamento em {N} documentos
- Adicionar comentário "Trabalhando hoje: {YYYY-MM-DD}"
- Atualizar YAML frontmatter de ADRs/Decisões se aplicável

Atualizar documentos fonte? (S/n)
```

**If yes:**

1. **Checkboxes in source documents:**
   - Read source document
   - Locate exact checkbox (matching text)
   - Add inline comment: `- [ ] [task] <!-- Trabalhando hoje: 2026-02-09 -->`

2. **ADRs and Decisions with YAML status:**
   - If `status: proposta` and user will work today
   - Update to `status: em-análise`
   - Add to document section: `**Análise iniciada em:** {YYYY-MM-DD}`

3. **Action tables in meeting notes:**
   - Do not modify (preserve table format)
   - Leave intact and only track in daily note

### Update Logging

```
✅ Daily note criada: [[{YYYY-MM-DD}]]

📝 Documentos atualizados ({N}):
- [[Doc1]] - 2 tarefas marcadas como em andamento
- [[ADR-002]] - Status atualizado: proposta → em-análise
- [[Meeting Note]] - Comentário adicionado

Resumo do dia:
🔴 {N} tarefas críticas (manhã) - {X}h
🟡 {N} tarefas importantes (tarde) - {Y}h
🟢 {N} opcionais

Boa produtividade! 🚀
```

---

## Edge Cases & Error Handling

### Edge Case 1: No Pending Items

**Response:**
```
Ótima notícia! Não encontrei itens pendentes urgentes.

Quer que eu ajude a:
- Revisar documentos em andamento para avançar?
- Planejar trabalho proativo (refatoração, documentação)?
- Criar um plano estratégico para a semana?
```

### Edge Case 2: Too Many Items (>50)

**Response:**
```
Encontrei {N} itens pendentes - bastante coisa!

Vou focar primeiro nos CRÍTICOS e com prazo para hoje.
O resto podemos revisar depois, se necessário.
```

**Action:** Automatically filter to top 20 by priority

### Edge Case 3: Time Conflict

**Warning:**
```
⚠️ Atenção: Tempo estimado total ({X}h) excede tempo disponível ({Y}h)

Precisamos priorizar e possivelmente:
- Delegar algumas tarefas
- Re-agendar itens menos críticos
- Reduzir escopo de algumas entregas
```

### Edge Case 4: Yesterday's Daily Note Doesn't Exist

**Response:**
```
Não encontrei diário de ontem. Começando análise do zero.
```

**Action:** Skip yesterday reading, focus on other sources

### Edge Case 5: Broken Wikilinks Detected

**Warning:**
```
⚠️ Alguns documentos referenciam arquivos que não encontrei:
- [[Link Quebrado]] mencionado em [[Doc Fonte]]

Quer que eu:
1) Ignore e continue
2) Remova as referências quebradas
3) Tente encontrar similaridades (fuzzy match)
```

### Edge Case 6: Invalid YAML

**Handling:**
```typescript
try {
  frontmatter = parseYAML(content);
} catch (error) {
  // Log warning but continue processing
  console.warn(`YAML frontmatter inválido em ${path}, ignorando metadata`);
  frontmatter = {};
}
```

### Edge Case 7: Daily Note Already Exists (Partially Filled)

Ask user for merge strategy (see Action 1 above)

### Edge Case 8: File Permission Error

**Error handling:**
```
❌ Erro ao ler arquivo: {path}
Motivo: {error.message}

Pulando este arquivo e continuando com os demais...
```

---

## Tools Used

This skill uses the following Claude Code tools:

- **Read** - Read daily notes, meeting notes, ADRs
- **Write** - Create new daily note
- **Edit** - Update source documents (add comments)
- **Grep** - Search files by content (checkboxes, wikilinks)
- **Glob** - Search files by pattern (e.g., `Certisign/07 - Reuniões/**/*.md`)
- **AskUserQuestion** - Ask interactive questions in Phases 2 and 3
- **Skill** - Invoke `obsidian:obsidian-markdown` for markdown validation

---

## Language and Formatting Standards

### Language
- **Primary language:** Portuguese (Brazil)
- **Tone:** Formal but accessible business Portuguese
- **Terminology:** Maintain consistency (e.g., "Squad" not "Equipe", "ADR" not "RDA")

### Date Formats
- **Files:** `YYYY-MM-DD.md`
- **Display:** `DD/MM/YYYY (dia-da-semana)`

### Markdown Standards
- **Wikilinks:** `[[Document Name]]` or `[[Document|Display]]`
- **Checkboxes:** `- [ ]` (pending) and `- [x]` (completed)
- **Callouts:** Only valid types (see Phase 3)
- **YAML frontmatter:** Required fields: `title`, `tags`, `date`

---

## Usage Examples

### Example 1: Normal Day with Multiple Sources

**User:** `/daily`

**Skill:**
1. Finds 15 tasks from yesterday, 8 meeting actions, 3 critical ADRs
2. Asks about day context (4h focused time, stakeholder meetings)
3. Prioritizes: 2 critical for morning, 3 important for afternoon
4. Enriches with wikilinks to people and documents
5. Creates daily note with structure
6. Offers to update source documents

**Result:** Clean daily plan with 5 prioritized tasks, time estimates, and context

### Example 2: Overwhelming Number of Tasks

**User:** `/daily`

**Skill:**
1. Finds 67 pending items
2. Warns about high number
3. Filters automatically to top 20 by score
4. Focuses questions on critical items only
5. Creates realistic plan for available time

**Result:** Manageable plan without overwhelm

### Example 3: Fresh Start (No History)

**User:** `/daily` (first time user or Monday)

**Skill:**
1. No yesterday's note found
2. Scans only current sources (meetings, docs)
3. Asks broader questions about priorities
4. Creates first daily note with strategic focus

**Result:** Initial structure established

---

## Verification Checklist

After running `/daily`, verify:

- [ ] Daily note created in correct path: `/Certisign/08 - Diário/{YYYY-MM-DD}.md`
- [ ] YAML frontmatter is valid
- [ ] All sections are present (Destaques, Contexto, Tarefas, etc)
- [ ] Markdown syntax is valid (no errors)
- [ ] Wikilinks are correctly formatted
- [ ] Only valid callout types are used
- [ ] Checkboxes use correct format `- [ ]`
- [ ] Portuguese language is correct
- [ ] Time estimates are reasonable
- [ ] Source documents updated if requested

---

## Integration with Other Skills

This skill integrates with:

- **`/daily-review`** - Reviews daily note at end of day
- **`/weekly`** - Reads weekly index as source
- **`/weekly-review`** - Aggregates daily notes for weekly review
- **`obsidian:obsidian-markdown`** - Validates markdown output

---

## Troubleshooting

### Problem: Skill doesn't find any tasks

**Solution:**
- Check if checkboxes use correct format `- [ ]` (not `- []` or `- [  ]`)
- Verify file paths match expected structure
- Check YAML frontmatter has correct field names

### Problem: Wikilinks are broken

**Solution:**
- Verify target documents exist
- Check for typos in document names
- Use fuzzy matching if exact name isn't found

### Problem: Time estimates are way off

**Solution:**
- Provide explicit time estimates in Phase 2 questions
- Skill learns from your feedback over time
- Adjust heuristic if needed

### Problem: Daily note merge conflicts

**Solution:**
- Choose option 3 (create new section) to preserve existing work
- Or manually merge after creation

---

## Notes for Skill Executor

**IMPORTANT INSTRUCTIONS:**

1. **Always operate in Portuguese (BR)** - All questions and output must be in Portuguese
2. **Follow the 4-phase workflow strictly** - Don't skip phases
3. **Wait for user responses** - Don't assume answers to AskUserQuestion
4. **Validate before writing** - Show preview and get confirmation
5. **Preserve existing content** - When merging, don't overwrite manually written sections
6. **Use only valid callout types** - See Phase 3 for complete list
7. **Handle errors gracefully** - Log warnings but continue processing
8. **Be conversational but professional** - This is a planning assistant, not just automation
9. **Track context throughout phases** - Remember user preferences from earlier questions
10. **Offer options, don't dictate** - User has final say on priorities

**Success criteria:**
- User has a clear, actionable daily plan
- Tasks are properly prioritized
- Context is enriched with wikilinks
- Markdown is valid and follows Obsidian standards
- User feels empowered, not overwhelmed
