---
name: obsidian-weekly-review
description: Weekly review assistant that aggregates all daily notes, calculates comprehensive metrics, identifies patterns, captures learnings, and prepares strategic input for next week's planning in Portuguese
---

# Weekly Review Skill

## When to Use This Skill

Use this skill:
- At the end of the week (usually Friday afternoon)
- When you want comprehensive metrics on the week
- To identify patterns and improvement opportunities
- To capture weekly learnings and reflections
- To prepare strategic input for next week's planning

**User trigger:** `/weekly-review`

## How It Works

This skill operates in **4 phases**:

1. **Aggregation** (Automated) - Collects all daily notes and weekly index
2. **Analysis** (Automated) - Calculates metrics and identifies patterns
3. **Retrospective** (Interactive) - Asks reflection questions
4. **Documentation** (Automated) - Creates comprehensive review document

### Expected Outcome

A weekly review document (`/Certisign/08 - Diário/Review - Semana {dates}.md`) with:
- ✅ Complete metrics (completion rates, time distribution)
- ✅ Highlights and accomplishments
- ✅ Learnings and insights
- ✅ What worked well
- ✅ What to improve
- ✅ Carry-over analysis
- ✅ Strategic actions for next week

---

## Phase 1: Aggregation

**Goal:** Collect all relevant data from the week

### Data Sources

#### 1. Weekly Index (if exists)
- **Path:** `/Certisign/00 - Dashboard/Índice Rápido - Semana *.md`
- **Extract:**
  - Week's objectives
  - Total planned tasks
  - Original time estimates
  - Focus areas

#### 2. All Daily Notes (Monday-Friday)
- **Path:** `/Certisign/08 - Diário/{YYYY-MM-DD}.md` (5 days)
- **Extract for each day:**
  - Planned tasks (total, by priority)
  - Completed tasks
  - Additional work done
  - Highlights
  - Learnings/Reflexões
  - Blockers mentioned

#### 3. Week Date Range

Calculate automatically:
- Start date: Last Monday (or current if today is Monday)
- End date: Friday of same week
- Week number of year

### Present Initial Summary

```
Review da Semana {DD/MM} a {DD/MM}!

📅 Semana {N} de {YYYY}

Agregando dados...

✅ Dados coletados:
- {N} daily notes encontrados (Seg-Sex)
- {1} weekly index encontrado
- {X} total de tarefas rastreadas
- {Y} tarefas concluídas

Analisando métricas...
```

---

## Phase 2: Analysis

**Goal:** Calculate comprehensive metrics and identify patterns

### Metrics to Calculate

#### Task Completion Metrics

```typescript
interface WeekMetrics {
  // Overall
  total_planned: number;
  total_completed: number;
  completion_rate: number; // (completed / planned) * 100
  additional_work: number; // Work not planned but done

  // By Priority
  critical: {
    planned: number;
    completed: number;
    rate: number;
  };
  important: {
    planned: number;
    completed: number;
    rate: number;
  };
  optional: {
    planned: number;
    completed: number;
    rate: number;
  };

  // By Day
  daily_completion: {
    monday: number;
    tuesday: number;
    wednesday: number;
    thursday: number;
    friday: number;
  };

  // Time
  estimated_hours: number;
  available_hours: number;
  utilization: number; // (estimated / available) * 100

  // Comparison
  vs_last_week: {
    completion_rate_diff: number;
    productivity_trend: 'up' | 'down' | 'stable';
  };
}
```

#### Pattern Detection

Analyze across 5 daily notes:

**Recurring Blockers:**
- Same blocker mentioned 2+ times → Pattern identified
- Example: "Aguardando X" mentioned Mon, Tue, Wed → Dependency bottleneck

**Productivity Patterns:**
- Which days had highest completion rates?
- Which days had most additional work (reactive)?
- Which days had most blockers?

**Category Distribution:**
- How much time on Pessoas vs Produto vs Processos vs Estratégia?
- Based on task descriptions and linked documents

**Carry-Over Analysis:**
- Tasks that appeared in multiple daily notes but never completed
- Why? (blocker, deprioritized, scope too large)

### Present Analysis

```
📊 Análise Completa da Semana {DD/MM} a {DD/MM}

## Números Gerais

| Métrica | Valor | Comparação |
|---------|-------|------------|
| Tarefas planejadas | {N} | {vs semana passada} |
| Tarefas concluídas | {X} ({%}%) | {trend} |
| Trabalho adicional | {Y} itens | {vs semana passada} |
| Tempo estimado | {A}h | - |
| Tempo disponível | {B}h | - |
| Utilização | {%}% | {vs semana passada} |

## Por Prioridade

| Prioridade | Planejadas | Concluídas | Taxa |
|------------|------------|------------|------|
| 🔴 Críticas | {A} | {X} | {%}% |
| 🟡 Importantes | {B} | {Y} | {%}% |
| 🟢 Opcionais | {C} | {Z} | {%}% |

## Produtividade por Dia

| Dia | Planejadas | Concluídas | Taxa | Notas |
|-----|------------|------------|------|-------|
| Seg {DD/MM} | {N} | {X} | {%}% | {destaque} |
| Ter {DD/MM} | {N} | {X} | {%}% | {destaque} |
| Qua {DD/MM} | {N} | {X} | {%}% | {destaque} |
| Qui {DD/MM} | {N} | {X} | {%}% | {destaque} |
| Sex {DD/MM} | {N} | {X} | {%}% | {destaque} |

## Distribuição de Esforço

{Se possível detectar por tags ou wikilinks}

| Categoria | Tempo/Tarefas | Percentual |
|-----------|---------------|------------|
| 👥 Pessoas | {X}h/{N} tarefas | {%}% |
| 🎯 Produto | {Y}h/{M} tarefas | {%}% |
| 📋 Processos | {Z}h/{P} tarefas | {%}% |
| 🎯 Estratégia | {W}h/{Q} tarefas | {%}% |

{Se não for possível detectar automaticamente, perguntar ao usuário}

## Padrões Identificados

### 🔍 Bloqueios Recorrentes
{Se detectados 2+ menções ao mesmo bloqueio}
- **{Bloqueio 1}** - Mencionado {N}x (dias: {lista})
- **{Bloqueio 2}** - Mencionado {M}x (dias: {lista})

### 📈 Tendências
- Dia mais produtivo: **{dia}** ({%}% conclusão)
- Dia menos produtivo: **{dia}** ({%}% conclusão)
- Pico de trabalho adicional: **{dia}** ({N} itens)

### 🔄 Carry-Overs Persistentes
{Tarefas que apareceram 3+ vezes sem conclusão}
- **{Task}** - Apareceu {N} dias, nunca concluída
  - Possível razão: {bloqueio detectado ou "escopo grande"}

---

Vamos agora refletir sobre a semana?
```

---

## Phase 3: Retrospective

**Goal:** Capture qualitative insights through reflection questions

### Question Sequence

#### Question 1: Highlights and Accomplishments

```
Quais foram as principais realizações da semana?

Pense em:
- Entregas importantes completadas
- Decisões críticas tomadas
- Problemas complexos resolvidos
- Relacionamentos fortalecidos
- Aprendizados significativos

{Também extrair dos daily notes, mas confirmar/enriquecer com usuário}

Liste os top 3-5 highlights da semana.
```

#### Question 2: What Worked Well

```
O que funcionou bem esta semana?

Exemplos:
- Práticas ou processos que ajudaram
- Ferramentas que facilitaram o trabalho
- Decisões que tiveram impacto positivo
- Momentos de boa colaboração
- Hábitos produtivos

Liste 3-5 coisas que quer continuar fazendo.
```

#### Question 3: What Didn't Work

```
O que não funcionou e pode ser melhorado?

Seja honesto sobre:
- Processos que atrapalharam
- Planejamento que falhou
- Estimativas que erraram
- Comunicação que faltou
- Distrações ou interrupções

Liste 3-5 áreas de melhoria.
```

#### Question 4: Blockers and Root Causes

```
{Se bloqueios recorrentes foram identificados}

Vi que "{Bloqueio}" foi mencionado {N}x esta semana.

Qual você acha que é a causa raiz?
- Falta de clareza/informação?
- Dependência de pessoa/time específico?
- Processo lento ou burocrático?
- Falta de priorização?
- Outro motivo?

Como podemos mitigar isso na próxima semana?
```

#### Question 5: Key Learnings

```
O que você aprendeu esta semana?

Considere:
- Técnicas ou tecnologias novas
- Insights sobre pessoas ou dinâmicas de time
- Entendimentos sobre o negócio
- Lições sobre planejamento ou execução
- Padrões que você notou

{Também agregar dos daily notes}

Liste 3-5 aprendizados principais.
```

#### Question 6: Objectives Achievement

```
{Se weekly index tinha objetivos definidos}

Objetivos da semana eram:
- {Objetivo 1}
- {Objetivo 2}
- {Objetivo 3}

Para cada um:
- ✅ Atingido completamente
- 🟡 Atingido parcialmente ({%}% ou contexto)
- ❌ Não atingido

Por quê? O que faltou?
```

#### Question 7: Carry-Overs Decision

```
{N} tarefas ficaram pendentes da semana:

🔴 Críticas não concluídas:
- {Task 1} - Por quê? {contexto}
- {Task 2} - Por quê? {contexto}

Para cada uma:
- 🔄 Continua crítica para próxima semana
- 🟡 Reduz prioridade
- ❌ Cancela/não é mais relevante
- 👥 Delega para {pessoa}
```

#### Question 8: Strategic Focus for Next Week

```
Baseado no que aconteceu esta semana, qual deveria ser o foco estratégico da próxima?

Considere:
- O que não foi concluído e precisa continuar?
- O que surgiu de novo e precisa atenção?
- Há eventos importantes na próxima semana?
- Qual área precisa de mais investimento?

Descreva o foco principal para próxima semana.
```

#### Question 9: OKR Scoring (Trimestral — fazer toda sexta)

```
Vamos atualizar o scoring dos OKRs do trimestre atual.

Abra [[OKRs]] e para cada Key Result ativo, defina:
- **Score:** 0.0 a 1.0 (progresso real em direção à meta)
- **Confiança:** 0.0 a 1.0 (probabilidade de atingir até o fim do trimestre)

Escala de referência:
- 🟢 0.7+ = No caminho certo
- 🟡 0.4-0.69 = Atenção necessária
- 🔴 <0.4 = Em risco, precisa de intervenção

Para cada KR, responda:
1. Qual o Score atual? (baseado em dados reais)
2. Qual sua Confiança? (baseado na trajetória)
3. O que está impactando positiva ou negativamente?

{Extrair lista de KRs ativos de [[OKRs]] se disponível}
```

---

## Phase 4: Documentation

> [!warning] Vault Write Protocol Obrigatório
> Antes de qualquer `Write`: compilar rascunho completo do review, exibir como preview no chat e aguardar aprovação. Ver **Vault Write Protocol** no CLAUDE.md para o protocolo completo. Uma seção ajustada NÃO cancela as demais — atualizar só aquela e mostrar rascunho novamente.

**Goal:** Create comprehensive review document

### Create Review Document

**Path:** `/Certisign/08 - Diário/Review - Semana {DD-DD MMM}.md`

**Example:** `Review - Semana 10-14 Fev.md`

**Template:**

```markdown
---
title: Review - Semana {DD-DD} de {Mês}
tags:
  - review
  - semanal
  - certisign
week: {N}
year: {YYYY}
date: {YYYY-MM-DD}
---

# Review - Semana {DD-DD} de {Mês} {YYYY}

**Semana {N} do ano** | [[Índice Rápido - Semana {DD-DD MMM}]]

---

## 📊 Métricas da Semana

### Números Gerais

| Métrica | Valor | Comparação |
|---------|-------|------------|
| Tarefas planejadas | {N} | {vs semana passada} |
| Tarefas concluídas | {X} ({%}%) | {trend: ↑/↓/→} |
| Trabalho adicional | {Y} itens | {vs semana passada} |
| Tempo estimado | {A}h | - |
| Tempo disponível | {B}h | - |
| Utilização | {%}% | {vs semana passada} |

### Por Prioridade

| Prioridade | Planejadas | Concluídas | Taxa de Conclusão |
|------------|------------|------------|-------------------|
| 🔴 Críticas | {A} | {X} | {%}% |
| 🟡 Importantes | {B} | {Y} | {%}% |
| 🟢 Opcionais | {C} | {Z} | {%}% |

### Produtividade por Dia

| Dia | Planejadas | Concluídas | Taxa | Destaques |
|-----|------------|------------|------|-----------|
| Seg {DD/MM} | {N} | {X} | {%}% | [[{YYYY-MM-DD}]] |
| Ter {DD/MM} | {N} | {X} | {%}% | [[{YYYY-MM-DD}]] |
| Qua {DD/MM} | {N} | {X} | {%}% | [[{YYYY-MM-DD}]] |
| Qui {DD/MM} | {N} | {X} | {%}% | [[{YYYY-MM-DD}]] |
| Sex {DD/MM} | {N} | {X} | {%}% | [[{YYYY-MM-DD}]] |

**Dia mais produtivo:** {dia} ({%}%)
**Dia menos produtivo:** {dia} ({%}%)

### Distribuição de Esforço

| Categoria | Tempo/Tarefas | Percentual |
|-----------|---------------|------------|
| 👥 Pessoas | {X}h / {N} tarefas | {%}% |
| 🎯 Produto | {Y}h / {M} tarefas | {%}% |
| 📋 Processos | {Z}h / {P} tarefas | {%}% |
| 🎯 Estratégia | {W}h / {Q} tarefas | {%}% |

---

## 🎯 Objetivos da Semana

{Se weekly index tinha objetivos}

| Objetivo | Status | Notas |
|----------|--------|-------|
| {Objetivo 1} | ✅/🟡/❌ | {Por quê/O que faltou} |
| {Objetivo 2} | ✅/🟡/❌ | {Por quê/O que faltou} |
| {Objetivo 3} | ✅/🟡/❌ | {Por quê/O que faltou} |

---

## 🌟 Destaques da Semana

{Agregado de daily notes + input do usuário}

### Principais Realizações

1. **{Destaque 1}**
   - {Detalhes ou impacto}
   - Documentos: [[Doc1]], [[Doc2]]

2. **{Destaque 2}**
   - {Detalhes ou impacto}

3. **{Destaque 3}**
   - {Detalhes ou impacto}

### Decisões Importantes

- [[ADR-XXX]] - {Decisão tomada}
- [[DEC-YYY]] - {Decisão tomada}

### Problemas Resolvidos

- {Problema 1} - {Como foi resolvido}
- {Problema 2} - {Como foi resolvido}

---

## 💡 Aprendizados

{Agregado de daily notes + input do usuário}

### Técnicos

- {Aprendizado técnico 1}
- {Aprendizado técnico 2}

### Sobre Pessoas/Time

- {Insight sobre dinâmicas}
- {Entendimento sobre colaboração}

### Sobre Processos

- {Aprendizado processual}

### Sobre Planejamento/Execução

- {Insight sobre como trabalhamos}

---

## ✅ O que Funcionou Bem

{Input do usuário}

1. **{Prática/processo 1}**
   - {Por que funcionou}
   - **Ação:** Continuar fazendo

2. **{Prática/processo 2}**
   - {Por que funcionou}
   - **Ação:** Continuar fazendo

3. **{Prática/processo 3}**
   - {Por que funcionou}
   - **Ação:** Continuar fazendo

---

## 🔧 O que Pode Melhorar

{Input do usuário}

1. **{Área de melhoria 1}**
   - **Problema:** {O que não funcionou}
   - **Impacto:** {Como afetou o trabalho}
   - **Ação:** {O que fazer diferente}

2. **{Área de melhoria 2}**
   - **Problema:** {O que não funcionou}
   - **Impacto:** {Como afetou o trabalho}
   - **Ação:** {O que fazer diferente}

3. **{Área de melhoria 3}**
   - **Problema:** {O que não funcionou}
   - **Impacto:** {Como afetou o trabalho}
   - **Ação:** {O que fazer diferente}

---

## 🔍 Padrões Identificados

### Bloqueios Recorrentes

> [!warning] Bloqueio: {Nome do bloqueio}
> **Ocorrências:** {N}x esta semana (dias: {lista})
> **Causa raiz:** {Análise do usuário}
> **Impacto:** {O que foi afetado}
> **Mitigação:** {Como evitar na próxima semana}

{Repetir para cada bloqueio recorrente}

### Tendências de Produtividade

- **Melhor período:** {Dia/período} - {Por que foi produtivo}
- **Período desafiador:** {Dia/período} - {O que interferiu}
- **Trabalho reativo:** {%}% do tempo em trabalho não planejado

### Carry-Overs Persistentes

> [!bug] Task que não avança: {Nome da task}
> **Apareceu:** {N} dias esta semana
> **Bloqueio:** {Por que não foi concluída}
> **Decisão:** {Continuar/Replanejar/Cancelar/Delegar}

{Repetir para cada carry-over problemático}

---

## 📋 Pendências para Próxima Semana

### 🔴 Críticas (Carry-over)

- [ ] {Task 1} - {Contexto por que não foi concluída}
  > [!danger] Prioridade máxima para próxima semana
- [ ] {Task 2} - {Contexto}

**Total:** {N} tarefas críticas

### 🟡 Importantes

- [ ] {Task 3} - {Contexto}
- [ ] {Task 4} - {Contexto}

**Total:** {M} tarefas importantes

### 🗑️ Canceladas/Não Mais Relevantes

- ~~{Task 5}~~ - {Por que foi cancelada}
- ~~{Task 6}~~ - {Por que não é mais relevante}

---

## 🎯 Foco Estratégico para Próxima Semana

{Input do usuário da Question 8}

**Área de foco:** {Pessoas/Produto/Processos/Estratégia}

**Contexto:**
{Por que este foco é importante agora}

**Objetivos sugeridos:**
1. {Objetivo sugerido 1}
2. {Objetivo sugerido 2}
3. {Objetivo sugerido 3}

**Ações preparatórias:**
- [ ] {Preparação necessária 1}
- [ ] {Preparação necessária 2}

---

## 🔗 Links Relacionados

### Daily Notes da Semana
- [[{Mon}]] - Segunda
- [[{Tue}]] - Terça
- [[{Wed}]] - Quarta
- [[{Thu}]] - Quinta
- [[{Fri}]] - Sexta

### Planejamento
- [[Índice Rápido - Semana {DD-DD MMM}]] - Weekly index

### Reviews
- [[Review - Semana {anterior}]] - Semana passada
- [[Review - Semana {seguinte}]] - Próxima semana (quando disponível)

### Documentos Importantes
{Wikilinks para ADRs, Decisões, docs mencionados durante a semana}

---

## 📝 Notas Adicionais

{Espaço livre para observações do usuário}

---

**Criado em:** {YYYY-MM-DD HH:mm} via `/weekly-review`
```

### Confirmation and Next Steps

```
✅ Review da semana completo!

📄 Documento: [[Review - Semana {DD-DD MMM}]]

📊 Resumo:
- Taxa de conclusão: {X/N}% ({trend} vs semana passada)
- Críticas cumpridas: {A/B}%
- Dia mais produtivo: {dia} ({%}%)
- Principais destaques: {N}
- Aprendizados capturados: {M}

{Se completion rate < 60%}
⚠️ Taxa de conclusão abaixo do ideal. Considere:
- Revisar estimativas de tempo
- Reduzir número de tarefas planejadas
- Identificar e remover bloqueios recorrentes

{Se completion rate > 80%}
🎉 Excelente taxa de conclusão! Continue assim!

{Se bloqueios recorrentes identificados}
⚠️ {N} bloqueios recorrentes identificados. Revisar estratégias de mitigação.

---

📋 Checklist de fechamento da semana:

Granola da semana:
- [ ] Todas as reuniões da semana classificadas?
- [ ] 1:1s com stakeholders → perfis atualizados?
- [ ] Decisões técnicas → ADRs criados/atualizados?
- [ ] Ações atribuídas a mim → tasks em daily notes?
- [ ] Reuniões informacionais → ignoradas com consciência?

OKRs:
- [ ] Score e Confiança de cada KR atualizado em [[OKRs]]?

---

💡 Próximos passos:

{Se é sexta-feira}
1. ✅ Review semanal concluído
2. 🔄 Descansar no fim de semana
3. 📅 Segunda-feira: Execute `/weekly` para planejar próxima semana

{Se não é sexta-feira}
1. ✅ Review semanal concluído
2. 📅 No início da próxima semana: Execute `/weekly` para planejar

Ótimo trabalho esta semana! 🚀
```

---

## Edge Cases & Error Handling

### Edge Case 1: Missing Daily Notes

**Response:**
```
⚠️ Atenção: Alguns daily notes não foram encontrados.

Encontrados: {N}/5 dias
Faltando: {lista de dias}

Vou fazer o review com os dados disponíveis, mas os números podem estar incompletos.

Quer continuar mesmo assim? (S/n)
```

### Edge Case 2: No Weekly Index

**Response:**
```
ℹ️ Não encontrei weekly index para esta semana.

Vou basear o review apenas nos daily notes individuais.

Nota: Para reviews mais ricos, considere usar `/weekly` no início da semana.
```

### Edge Case 3: First Week (No Comparison Data)

**Response:**
```
ℹ️ Esta é sua primeira semana de review!

Não tenho dados de semanas anteriores para comparação.

A partir da próxima semana, vou mostrar tendências e comparações.
```

### Edge Case 4: Very High Completion (>95%)

**Celebratory but cautious:**
```
🎉 {X}% de conclusão - impressionante!

Isso pode significar:
✅ Excelente execução e planejamento realista
✅ Boa gestão de tempo e foco
⚠️ Ou... planejamento muito conservador?

Reflexão: Você está sendo desafiado o suficiente?
Há espaço para ser mais ambicioso no planejamento?
```

### Edge Case 5: Very Low Completion (<40%)

**Supportive and constructive:**
```
Vi que apenas {X}% das tarefas foram concluídas.

Isso geralmente indica:
- Estimativas muito otimistas
- Muitos imprevistos ou trabalho reativo
- Planejamento de tarefas muito grandes
- Bloqueios externos significativos

Vamos identificar o que aconteceu para ajustar próxima semana.
```

---

## Tools Used

- **Read** - Read all daily notes, weekly index, previous review
- **Write** - Create review document
- **Glob** - Find daily notes by pattern
- **AskUserQuestion** - Interactive retrospective questions
- **Skill** - Suggest `/weekly` after review

---

## Integration with Other Skills

This skill integrates with:

- **`/daily`** - Reads all daily notes from the week
- **`/daily-review`** - Each daily review feeds into weekly review
- **`/weekly`** - Reads weekly index for objectives
- **`/weekly` (next)** - Can trigger next week's planning after review

**Data Flow:**
```
/weekly (beginning of week)
  ↓
/daily (each day) + /daily-review (each evening)
  ↓
/weekly-review (end of week) → aggregates all
  ↓
/weekly (next week) ← uses previous review as input
```

---

## Usage Examples

### Example 1: Successful Week

**User:** `/weekly-review`

**Skill:**
1. Finds 5/5 daily notes + weekly index
2. Calculates 85% completion rate
3. Identifies best day (Thursday, 100%)
4. Asks retrospective questions
5. User shares highlights and learnings
6. Creates comprehensive review document
7. Suggests `/weekly` for next week

**Result:** Celebration + clear view of what worked

### Example 2: Challenging Week

**User:** `/weekly-review`

**Skill:**
1. Finds 4/5 daily notes (Wednesday missing)
2. Calculates 45% completion rate
3. Identifies recurring blocker (3x mentions)
4. Asks what didn't work
5. User explains production incident consumed 2 days
6. Creates review with context
7. Suggests adjusted planning for next week

**Result:** Understanding of challenges + mitigation strategies

### Example 3: First Week Ever

**User:** `/weekly-review`

**Skill:**
1. No previous data for comparison
2. Establishes baseline metrics
3. Captures initial patterns
4. Documents starting point
5. Sets expectations for future comparisons

**Result:** Foundation for continuous improvement

---

## Notes for Skill Executor

**IMPORTANT INSTRUCTIONS:**

1. **Be data-driven but empathetic** - Numbers tell part of story, context matters
2. **Identify patterns, not just numbers** - Recurring issues are more valuable than one-time metrics
3. **Celebrate wins genuinely** - Acknowledge accomplishments, especially high completion rates
4. **Be constructive on challenges** - Low completion isn't failure, it's learning
5. **Connect past to future** - Review should inform next week's planning
6. **Capture learnings while fresh** - Encourage detailed reflection
7. **Don't judge, facilitate** - Create safe space for honest retrospection
8. **Make it actionable** - Every insight should lead to an action
9. **Keep it comprehensive but not overwhelming** - Balance detail with readability
10. **Link to continuous improvement** - Position review as part of growth cycle

**Success criteria:**
- Complete metrics calculated and presented
- Patterns identified (especially blockers and productivity trends)
- Qualitative insights captured (highlights, learnings, improvements)
- Clear connection between this week's performance and next week's focus
- User feels sense of closure on the week
- User has strategic input ready for `/weekly`
- Review document is comprehensive reference for future
