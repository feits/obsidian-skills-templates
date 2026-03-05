---
name: obsidian-weekly
description: Weekly planning assistant that aggregates pending tasks, distributes work across 5 days, identifies dependencies, and creates structured weekly index documents in Portuguese
---

# Weekly Planning Skill

## When to Use This Skill

Use this skill:
- At the start of a new week (usually Monday morning)
- When you want to plan the entire week strategically
- To distribute high-level goals across multiple days
- To identify dependencies and coordinate with others

**User trigger:** `/weekly`

## How It Works

This skill operates in **4 phases**:

1. **Discovery** (Automated) - Aggregates tasks for the week
2. **Week Context** (Interactive) - Understands the week's constraints and focus
3. **Distribution** (Interactive) - Distributes tasks across 5 days
4. **Index Creation** (Automated) - Creates weekly index document

### Expected Outcome

A weekly index document (`/Certisign/00 - Dashboard/Índice Rápido - Semana {dates}.md`) with:
- ✅ Week's strategic objectives
- ✅ Daily distribution (Monday-Friday)
- ✅ Dependencies and delegations identified
- ✅ Important events/meetings noted
- ✅ Success metrics defined

---

## Phase 1: Discovery

**Goal:** Aggregate all tasks and commitments for the upcoming week

### Task Sources

#### 1. Previous Weekly Index (if exists)
- **Path:** `/Certisign/00 - Dashboard/Índice Rápido - Semana *.md` (last week)
- **Extract:** Uncompleted items that carry over

#### 2. Last Week's Daily Notes
- **Path:** `/Certisign/08 - Diário/{last-week}/*.md`
- **Extract:** Pending items from "Próximos Passos"

#### 3. Meeting Notes with Weekly Deadlines
- **Path:** `/Certisign/07 - Reuniões/**/*.md`
- **Filter:** Actions with deadlines like "Esta semana", "Próxima semana", or specific dates in target week
- **Extract:** Action tables

#### 4. ADRs and Decisions
- **Path:** `/Certisign/01 - Produto/**/*.md`
- **Filter:** `status: proposta` OR `status: em-andamento` with deadlines this week
- **Extract:** Decision points and action items

#### 5. Strategic Documents
- **Path:** `/Certisign/10 - Estratégia/**/*.md`
- **Extract:** OKRs with milestones or key results due this week

#### 6. High Priority Documents
- **Path:** `/Certisign/**/*.md`
- **Filter:** `priority: crítica` OR `priority: alta`
- **Extract:** Pending checkboxes

#### 7. ADR Lifecycle Check (Vencidos)
- **Path:** `/Certisign/01 - Produto/ADRs/**/*.md`
- **Filter:** `status: proposta` OR `status: em-revisão`
- **Check:** `file.mtime` — modificados há mais de 14 dias
- **Extract:** Nome do ADR, status atual, data da última modificação
- **Se encontrar ADRs vencidos, sinalizar como item de agenda prioritário:**

```
⚠️ ADRs Vencidos (>14 dias sem decisão):

- [[ADR-XXX Nome]] — status: {proposta/em-revisão} — última modificação: {DD/MM}
- [[ADR-YYY Nome]] — status: {proposta/em-revisão} — última modificação: {DD/MM}

Regra: Nenhum ADR deve permanecer em proposta ou em-revisão por mais de 2 semanas.
Ação sugerida: Agendar ADR Review Board ou forçar decisão esta semana.
```

### Present Summary

```
Vamos planejar a semana de {DD/MM} a {DD/MM}!

📅 Semana {N} de {YYYY}

Analisando pendências...

✅ Análise completa!

Encontrei:
- {N} tarefas pendentes da semana passada
- {N} ações de reuniões para esta semana
- {N} ADRs/decisões aguardando progresso
- {N} milestones estratégicos
- {N} documentos de alta prioridade

Total: {N} itens para distribuir em 5 dias úteis

Vamos estruturar?
```

---

## Phase 2: Week Context

**Goal:** Understand the week's constraints, focus areas, and important events

### Question Sequence

#### Question 1: Strategic Objectives

```
Quais são os principais objetivos desta semana?

Pense em:
- Entregas importantes (releases, demos, apresentações)
- Decisões críticas que precisam ser tomadas
- Projetos que precisam avançar
- Temas estratégicos para focar

Liste 2-4 objetivos principais.
```

#### Question 2: Calendar and Events

```
Quais eventos importantes há na semana?

Exemplos:
- Reuniões críticas ou demos
- Deadlines externos
- Feriados ou meio-períodos
- Bloqueios de agenda (treinamentos, workshops)

Para cada dia:
- Segunda: {eventos}
- Terça: {eventos}
- Quarta: {eventos}
- Quinta: {eventos}
- Sexta: {eventos}
```

#### Question 3: Available Time per Day

```
Quanto tempo de trabalho focado você estima ter por dia?

Considere:
- Reuniões recorrentes
- Tempo de gestão/operacional
- Imprevistos esperados

Digite para cada dia ou um valor médio:
- Segunda: {X}h
- Terça: {X}h
- Quarta: {X}h
- Quinta: {X}h
- Sexta: {X}h

Ou: "{Y}h por dia em média"
```

#### Question 4: Focus Areas

```
Há alguma área de foco prioritária esta semana?

Opções:
- 👥 Pessoas (1:1s, onboarding, feedback)
- 🎯 Produto (features, ADRs, decisões técnicas)
- 📋 Processos (melhorias, documentação, qualidade)
- 🎯 Estratégia (OKRs, planejamento, visão)
- ⚖️ Balanceado (mix de todas)

Ou especifique outra prioridade.
```

---

## Phase 3: Distribution

**Goal:** Distribute tasks across 5 days based on priority and constraints

### Automatic Distribution Algorithm

**Step 1: Categorize by Priority**

Use same scoring as `/daily`:
```
Score =
  (priority_crítica ? 100 : 0) +
  (priority_alta ? 50 : 0) +
  (status_proposta ? 30 : 0) +
  (deadline_this_week ? 60 : 0) +
  (strategic_milestone ? 70 : 0) +
  (blocks_others ? 90 : 0)
```

**Step 2: Day-Based Distribution Pattern**

Default pattern (adjustable based on user input):

**🔴 SEGUNDA:**
- Critical and urgent items
- Planning and alignment meetings
- Items that unblock others
- Time: 30-40% of critical tasks

**🟡 TERÇA-QUARTA-QUINTA:**
- Execution days
- High and medium priority items
- Strategic work requiring deep focus
- Time: 50-60% of total work

**🟢 SEXTA:**
- Wrap-up tasks
- Reviews and retrospectives
- Preparation for next week
- Lower priority but important items
- Time: 10-20% of work

**Step 3: Consider Dependencies**

- Tasks that block others → Earlier in week
- Tasks waiting on others → Later in week (with follow-up earlier)
- Sequential tasks → Spread across days in order

### Present Distribution Proposal

```
Baseado nos {N} itens e suas prioridades, sugiro:

📊 Distribuição por Prioridade:
- 🔴 Críticas: {A} tarefas ({X}h estimado)
- 🟡 Altas: {B} tarefas ({Y}h estimado)
- 🟢 Médias/Baixas: {C} tarefas ({Z}h estimado)

📅 Distribuição por Dia:

🔴 SEGUNDA {DD/MM} - Crítico & Planejamento
{Lista de 3-5 tarefas mais críticas}
**Tempo estimado:** {X}h (disponível: {Y}h)

🟡 TERÇA {DD/MM} - Execução
{Lista de tarefas importantes}
**Tempo estimado:** {X}h (disponível: {Y}h)

🟡 QUARTA {DD/MM} - Execução
{Lista de tarefas importantes}
**Tempo estimado:** {X}h (disponível: {Y}h)

🟡 QUINTA {DD/MM} - Execução & Decisões
{Lista de tarefas + ADRs para decidir}
**Tempo estimado:** {X}h (disponível: {Y}h)

🟢 SEXTA {DD/MM} - Wrap-up & Review
{Lista de fechamento + preparação}
**Tempo estimado:** {X}h (disponível: {Y}h)

---

⚠️ {Se houver conflito de tempo:}
Tempo total estimado ({T}h) excede disponível ({A}h)

Sugestões:
- Delegar: {tarefas que podem ser delegadas}
- Adiar: {tarefas que podem esperar semana seguinte}
- Reduzir escopo: {tarefas que podem ser simplificadas}

---

Essa distribuição faz sentido?

Opções para ajustar:
1) Aprovar como está
2) Mover tarefas entre dias
3) Remover/adiar algumas tarefas
4) Adicionar novos itens
```

#### Follow-up: Dependencies and Delegations

```
Identifiquei {N} tarefas que dependem de outras pessoas:

👥 Dependências:
- {Task 1} - Aguardando [[Pessoa]] para {ação}
- {Task 2} - Precisa decisão de [[Stakeholder]]

Quer que eu:
1) Adicione follow-ups no dia apropriado (ex: cobrar na terça se não vier na segunda)
2) Crie tarefas de alinhamento antes das tarefas dependentes
3) Marque como bloqueadas para não contar no planejamento
```

---

## Phase 4: Index Creation

> [!warning] Vault Write Protocol Obrigatório
> Antes de qualquer `Write`: compilar rascunho completo do índice semanal, exibir como preview no chat e aguardar aprovação. Ver **Vault Write Protocol** no CLAUDE.md para o protocolo completo. Uma seção ajustada NÃO cancela as demais — atualizar só aquela e mostrar rascunho novamente.

**Goal:** Create structured weekly index document

### Create Weekly Index

**Path:** `/Certisign/00 - Dashboard/Índice Rápido - Semana {DD-DD MMM}.md`

**Example:** `Índice Rápido - Semana 10-14 Fev.md`

**Template:**

```markdown
---
title: Semana {DD-DD} de {Mês}
tags:
  - planejamento
  - semanal
  - certisign
week: {N}
year: {YYYY}
---

# Semana {DD-DD} de {Mês} {YYYY}

**Semana {N} do ano** | [[{link para semana anterior}]] | [[{link para semana seguinte}]]

---

## 🎯 Objetivos da Semana

{User input from Phase 2 - Question 1}

### Métricas de Sucesso

- [ ] {Objective 1 - measurable}
- [ ] {Objective 2 - measurable}
- [ ] {Objective 3 - measurable}

---

## 📅 Eventos e Compromissos Importantes

| Dia | Evento | Horário | Notas |
|-----|--------|---------|-------|
| Seg {DD/MM} | {evento} | {hora} | {contexto} |
| Ter {DD/MM} | {evento} | {hora} | {contexto} |
| ... | ... | ... | ... |

---

## 📋 Distribuição Diária

### 🔴 Segunda {DD/MM} - Crítico & Planejamento

**Foco:** {Focus area for the day}
**Tempo disponível:** {X}h focado

#### Tarefas

- [ ] {Task 1} ({time}) [[Source Doc]]
  > [!info] Contexto: {why this task}
- [ ] {Task 2} ({time}) [[Source Doc]]
- [ ] {Task 3} ({time}) [[Source Doc]]

**Estimativa total:** {X}h

---

### 🟡 Terça {DD/MM} - Execução

**Foco:** {Focus area}
**Tempo disponível:** {Y}h focado

#### Tarefas

- [ ] {Task 4} ({time}) [[Source Doc]]
- [ ] {Task 5} ({time}) [[Source Doc]]
  > [!warning] Dependência: Aguardando [[Pessoa]]

**Estimativa total:** {Y}h

---

### 🟡 Quarta {DD/MM} - Execução

**Foco:** {Focus area}
**Tempo disponível:** {Z}h focado

#### Tarefas

- [ ] {Task 6} ({time}) [[Source Doc]]
- [ ] {Task 7} ({time}) [[Source Doc]]

**Estimativa total:** {Z}h

---

### 🟡 Quinta {DD/MM} - Execução & Decisões

**Foco:** {Focus area}
**Tempo disponível:** {W}h focado

#### Tarefas

- [ ] {Task 8} ({time}) [[Source Doc]]
- [ ] [[ADR-XXX Nome]] - Tomar decisão ({time})

**Estimativa total:** {W}h

---

### 🟢 Sexta {DD/MM} - Wrap-up & Review

**Foco:** Fechamento e preparação
**Tempo disponível:** {V}h focado

#### Tarefas

- [ ] {Wrap-up task 1} ({time})
- [ ] {Wrap-up task 2} ({time})
- [ ] Review da semana (`/weekly-review`)

**Estimativa total:** {V}h

---

## 👥 Delegações e Follow-ups

| Task | Delegado/Aguardando | Follow-up | Status |
|------|---------------------|-----------|--------|
| {Ação} | [[Pessoa]] | {Dia} | ⏳ Aguardando |
| {Ação} | [[Stakeholder]] | {Dia} | ⏳ Aguardando |

---

## 🚧 Riscos e Bloqueios Identificados

> [!warning] Risco: {Description}
> **Mitigação:** {Action plan}
> **Responsável:** [[Pessoa]]

> [!danger] Bloqueio Crítico: {Description}
> **Impacto:** {What it blocks}
> **Ação:** {How to unblock}

---

## 📊 Resumo de Capacidade

| Métrica | Valor |
|---------|-------|
| Tarefas planejadas | {N} |
| Tempo estimado total | {T}h |
| Tempo disponível | {A}h |
| Utilização | {T/A}% |
| Críticas | {C} |
| Dependências externas | {D} |

---

## 🔗 Links Relacionados

### Documentos de Referência
{Wikilinks to all ADRs, Decisions, Strategic docs mentioned}

### Semanas
- [[Semana {anterior}]] - Semana passada
- [[Semana {seguinte}]] - Próxima semana

### Reviews
- [[Review - Semana {anterior}]] - Review da semana passada (se existir)

---

## 📝 Notas da Semana

[Espaço livre para notas durante a semana]

---

**Criado em:** {YYYY-MM-DD HH:mm} via `/weekly`
**Última atualização:** {YYYY-MM-DD HH:mm}
```

### Confirmation Message

```
✅ Weekly index criado!

📄 Documento: [[Índice Rápido - Semana {DD-DD MMM}]]

📊 Resumo da Semana:
- Objetivos: {N}
- Tarefas: {T} distribuídas em 5 dias
- Tempo estimado: {H}h (disponível: {A}h)
- Utilização: {%}%

🎯 Foco principal: {user's focus area}

---

💡 Sugestão:
- Use `/daily` toda manhã para plano diário baseado neste weekly index
- Use `/daily-review` toda tarde para atualizar progresso
- Use `/weekly-review` na sexta para review completo da semana

Boa semana! 🚀
```

---

## Edge Cases & Error Handling

### Edge Case 1: Too Many Tasks for Week

**Response:**
```
⚠️ Atenção: Encontrei {N} tarefas para uma semana com {A}h disponíveis.

Tempo estimado: {T}h ({X}% de sobrecarga)

Precisamos priorizar. Vou mostrar apenas as {M} mais críticas.

O resto podemos:
- Delegar
- Adiar para próxima semana
- Marcar como "backlog" para quando houver tempo
```

### Edge Case 2: Unbalanced Distribution

**Warning:**
```
⚠️ Distribuição desbalanceada:

- Segunda: {X}h estimado (disponível: {Y}h) ⚠️
- Terça: {A}h estimado (disponível: {B}h) ✅
- ...

Quer redistribuir para balancear melhor a carga?
```

### Edge Case 3: Many Dependencies

**Highlight:**
```
⚠️ Vi que {N} tarefas dependem de outras pessoas.

Isso representa {%}% do seu trabalho da semana.

Sugestões:
- Agendar alinhamentos no início da semana
- Ter plano B para cada dependência
- Focar em tarefas independentes primeiro
```

### Edge Case 4: First Week (No History)

**Response:**
```
Parece ser a primeira vez usando `/weekly`!

Como não tenho histórico, vou focar em:
- Documentos de alta prioridade
- Itens estratégicos
- Próximas reuniões e compromissos

Nas próximas semanas, vou ter mais contexto de carry-overs.
```

---

## Tools Used

- **Read** - Read previous weekly index, daily notes, meeting notes, ADRs
- **Write** - Create new weekly index
- **Glob** - Find files by pattern
- **Grep** - Search for checkboxes and action tables
- **AskUserQuestion** - Interactive planning questions
- **Skill** - Suggest `/daily` after creation

---

## Integration with Other Skills

This skill integrates with:

- **`/daily`** - Reads weekly index as source for daily planning
- **`/weekly-review`** - Weekly review reads this index for metrics
- **Previous `/weekly-review`** - Can read last week's review as input for this week

**Data Flow:**
```
/weekly-review (last week)
  ↓
/weekly (this week) → creates weekly index
  ↓
/daily (each day) → reads weekly index
  ↓
/daily-review (each day) → updates progress
  ↓
/weekly-review (end of week) → aggregates all dailies
```

---

## Usage Examples

### Example 1: Normal Week

**User:** `/weekly`

**Skill:**
1. Finds 25 tasks from various sources
2. Asks about objectives → User wants to focus on onboarding
3. Asks about calendar → Demo on Thursday
4. Distributes: Heavy Monday-Tuesday, lighter Friday
5. Creates weekly index with balanced load

**Result:** Clear 5-day plan with onboarding tasks prioritized

### Example 2: Short Week (Holiday)

**User:** `/weekly`

**Skill:**
1. Finds 30 tasks
2. User mentions Friday is holiday (4-day week)
3. Recalculates capacity for 4 days
4. Redistributes to avoid overload
5. Suggests moving non-critical to next week

**Result:** Realistic plan for 4 days

### Example 3: Many Meetings Week

**User:** `/weekly`

**Skill:**
1. User mentions 15h of meetings across week
2. Calculates: Only 25h for focused work
3. Filters to top 15 critical tasks
4. Schedules prep work before important meetings
5. Suggests delegating 5 tasks

**Result:** Focused plan acknowledging meeting load

---

## Notes for Skill Executor

**IMPORTANT INSTRUCTIONS:**

1. **Think week-level, not day-level** - Focus on strategic distribution, `/daily` handles day details
2. **Balance is key** - Don't overload any single day
3. **Dependencies matter** - Sequence tasks logically across days
4. **Be realistic about capacity** - Better to under-plan than over-commit
5. **Connect to objectives** - Every task should tie to one of the week's objectives
6. **Front-load critical work** - Monday-Tuesday for highest priority
7. **Reserve Friday for closure** - Avoid planning critical work for Friday
8. **Identify risks early** - Call out dependencies and blockers upfront
9. **Create actionable plan** - User should be able to start Monday with clarity
10. **Link to daily workflow** - Make it easy to use `/daily` from this index

**Success criteria:**
- Weekly index is comprehensive but not overwhelming
- Distribution is balanced across 5 days
- Dependencies and delegations are clearly marked
- Realistic time estimates and capacity
- Clear connection to strategic objectives
- User feels prepared for the week ahead
