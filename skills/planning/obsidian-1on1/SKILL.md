---
name: obsidian-1on1
description: 1:1 meeting preparation assistant that aggregates context about a person, analyzes previous 1:1s, identifies discussion topics, and creates structured preparation documents for team members and stakeholders in Portuguese
---

# 1:1 Preparation Skill

## When to Use This Skill

Use this skill:
- Before a 1:1 meeting with a team member or stakeholder
- When you want to prepare comprehensively for a meaningful conversation
- To ensure you don't miss important follow-ups or topics
- To track 1:1 history and relationship context

**User trigger:** `/1on1`

## How It Works

This skill operates in **4 phases**:

1. **Person Identification** (Interactive) - Identify who the 1:1 is with
2. **Context Aggregation** (Automated) - Collect all relevant context about the person
3. **Topic Identification** (Interactive) - Identify and prioritize discussion topics
4. **Document Creation** (Automated) - Create structured preparation document

### Expected Outcome

A 1:1 preparation document with:
- ✅ Context from previous 1:1s and pending follow-ups
- ✅ Recent interactions and mentions in daily notes
- ✅ Related projects and documents
- ✅ Structured agenda with topics and questions
- ✅ Space for notes during the meeting
- ✅ Action items table

---

## Phase 1: Person Identification

**Goal:** Identify who the 1:1 is with and type of relationship

### Person Selection

**Ask user:**
```
Com quem é o 1:1?

{If existing 1:1 history found in vault:}
Pessoas com histórico de 1:1:
- [[Pessoa 1]] - Último 1:1: {data}
- [[Pessoa 2]] - Último 1:1: {data}
- [[Pessoa 3]] - Último 1:1: {data}

Ou digite o nome se é o primeiro 1:1.
```

**Search for existing 1:1s:**
- **Path:** `/Certisign/07 - Reuniões/**/*1-1*.md` or `/Certisign/07 - Reuniões/**/1:1*.md`
- **Pattern:** Files with "1-1" or "1:1" and person's name
- **Extract:** Most recent date

### Relationship Type

**Ask user:**
```
Qual o tipo de 1:1?

1) 👥 **Time (liderado direto)**
   - Foco: Desenvolvimento, feedback, carreira, bem-estar
   - Cadência típica: Quinzenal ou semanal

2) 🤝 **Stakeholder (liderança/áreas relacionadas)**
   - Foco: Alinhamento estratégico, demandas, relacionamento
   - Cadência típica: Mensal

3) 👔 **Par/Colega (mesmo nível)**
   - Foco: Colaboração, sync de trabalho, suporte mútuo
   - Cadência típica: Conforme necessário

Escolha o tipo (1-3):
```

Store: `relationship_type` and `meeting_type` for later use

---

## Phase 2: Context Aggregation

**Goal:** Collect all relevant context about the person from across the vault

### Data Sources

#### 1. Previous 1:1s

**Path:** `/Certisign/07 - Reuniões/**/*1-1 {Nome}*.md`

**If found:**
- Read most recent 1:1 document
- Extract:
  - Date of last 1:1
  - Follow-up actions (from action table)
  - Topics discussed
  - Key notes

**Present:**
```
Último 1:1 com [[{Nome}]]: {DD/MM/YYYY} (há {N} dias)

Follow-ups pendentes:
- {Action 1} - Status: {status}
- {Action 2} - Status: {status}

Tópicos discutidos:
- {Topic 1}
- {Topic 2}
```

#### 2. Person Profile

**Path:** `/Certisign/02 - Time e Pessoas/{Nome}.md`

**If found:**
- Read profile document
- Extract:
  - Role/Squad
  - Current projects
  - Development areas
  - Any notes about person

**Present:**
```
Perfil de [[{Nome}]]:
- Cargo: {role}
- Squad: [[{squad}]]
- Projetos atuais: {projects}
- Áreas de desenvolvimento: {areas}
```

#### 2.5 Energia Signal (Apenas para Liderados Diretos)

**Condição:** Executar APENAS se `relationship_type = liderado`

**Path:** `/Certisign/02 - Time e Pessoas/Saúde do Time/Métricas de Saúde.md`

**Buscar:** Nome da pessoa na tabela de Métricas de Saúde — coluna "Energia Signal"

**Se encontrar e status for Watch ou Concern:**

```
⚠️ Energia Signal de [[{Nome}]]: {Watch/Concern}

{Se Watch}
Atenção: Sinal de atenção registrado. Considere incluir na pauta:
- Check-in mais profundo sobre motivação e bem-estar
- Fatores que podem estar afetando energia/engajamento
- Como você (como líder) pode apoiar

{Se Concern}
🚨 Preocupação: Sinal crítico registrado. Priorize na pauta:
- Conversa direta sobre como a pessoa está se sentindo
- Identificar causas de baixo engajamento/energia
- Plano de suporte imediato

Fonte: [[Métricas de Saúde]] — atualizar após o 1:1 se status mudar
```

**Se Green ou não encontrar:** Não mencionar — incluir apenas se há algo relevante a endereçar.

#### 3. Mentions in Recent Daily Notes

**Path:** `/Certisign/08 - Diário/*.md` (last 14 days)

**Search for:**
- Wikilinks `[[{Nome}]]`
- Plain mentions of person's first name
- Context around mentions (same paragraph)

**Present:**
```
Menções recentes (últimas 2 semanas):

- {DD/MM} - [[{daily note}]]: "{context snippet}"
- {DD/MM} - [[{daily note}]]: "{context snippet}"

{N} menções no total
```

#### 4. Tasks/Actions Related to Person

**Path:** `/Certisign/**/*.md`

**Search for:**
- Action tables where `Responsável = {Nome}`
- Checkboxes mentioning `[[{Nome}]]`
- Pending items only

**Present:**
```
Ações/Tarefas relacionadas a [[{Nome}]]:

✅ Concluídas:
- {Task 1} - [[Source]]

⏳ Pendentes:
- {Task 2} - Prazo: {deadline} - [[Source]]
- {Task 3} - Prazo: {deadline} - [[Source]]

{N} pendentes, {M} concluídas
```

#### 5. Meeting Notes with Person

**Path:** `/Certisign/07 - Reuniões/**/*.md`

**Search for:**
- Meeting notes mentioning `[[{Nome}]]` (last 30 days)
- Exclude previous 1:1s (already covered)

**Present:**
```
Reuniões recentes com [[{Nome}]] (últimos 30 dias):

- {DD/MM} - [[{Meeting}]]: {brief context}
- {DD/MM} - [[{Meeting}]]: {brief context}

{N} reuniões encontradas
```

#### 6. Related Documents

**Path:** `/Certisign/**/*.md`

**Search for:**
- ADRs, Decisions where person is mentioned
- Documents where person is listed as responsible or participant
- Strategic docs related to person's squad/area

**Present:**
```
Documentos relacionados:

ADRs/Decisões:
- [[ADR-XXX]] - {status}
- [[DEC-YYY]] - {status}

Estratégia/Produto:
- [[Doc 1]] - {brief context}
- [[Doc 2]] - {brief context}

{N} documentos encontrados
```

### Summary Presentation

```
📋 Contexto agregado para [[{Nome}]]:

✅ {N} follow-ups do último 1:1 ({X} pendentes)
✅ {M} menções em daily notes (últimas 2 semanas)
✅ {P} tarefas/ações relacionadas ({Y} pendentes)
✅ {Q} reuniões recentes (últimos 30 dias)
✅ {R} documentos relacionados

Vamos identificar os tópicos para discutir?
```

---

## Phase 3: Topic Identification

**Goal:** Identify and prioritize discussion topics based on context and relationship type

### Base Topics by Relationship Type

#### For "Time (liderado)" type:

**Ask user:**
```
Para 1:1s com time, sugiro estes tópicos padrão:

**Sempre incluir:**
- 👋 Check-in pessoal (como está se sentindo?)
- 💼 Projetos atuais e desafios
- 🎯 Desenvolvimento e carreira

**Considerar também:**
- 📝 Feedback (dar ou receber)
- 🤝 Relacionamentos e dinâmicas de time
- 🧠 Aprendizados e crescimento
- 🚧 Bloqueios ou necessidades de suporte
- 🎉 Reconhecimento de conquistas

Quais destes quer incluir neste 1:1?
```

#### For "Stakeholder" type:

**Ask user:**
```
Para 1:1s com stakeholders, sugiro:

**Sempre incluir:**
- 🎯 Alinhamento estratégico
- 📊 Status de demandas e projetos
- 🤝 Relacionamento e expectativas

**Considerar também:**
- 📋 Novas solicitações ou prioridades
- ⚠️ Riscos ou impedimentos
- 💡 Oportunidades de colaboração
- 🔄 Feedback mútuo

Quais destes quer incluir neste 1:1?
```

#### For "Par/Colega" type:

**Ask user:**
```
Para 1:1s com pares, sugiro:

**Sempre incluir:**
- 🔄 Sync de trabalho em andamento
- 🤝 Pontos de colaboração
- 🧩 Dependências entre times/áreas

**Considerar também:**
- 💡 Troca de ideias e aprendizados
- 🚧 Desafios comuns
- 📈 Oportunidades de melhoria
- 🎯 Alinhamento de abordagens

Quais destes quer incluir neste 1:1?
```

### Context-Based Topics

**Add automatically based on context:**

**If pending follow-ups from last 1:1:**
```
Tópico automático adicionado:
📌 **Follow-ups do último 1:1**
- {N} itens pendentes para revisar
```

**If pending tasks/actions:**
```
Tópico automático adicionado:
✅ **Ações e tarefas em andamento**
- {M} tarefas pendentes para discutir
```

**If ADRs/Decisions awaiting input:**
```
Tópico automático adicionado:
📋 **Decisões aguardando input**
- [[ADR-XXX]] - Precisa opinião/decisão
- [[DEC-YYY]] - Aguardando análise
```

**If recent blocker mentions:**
```
Tópico automático adicionado:
🚧 **Bloqueios identificados**
- Mencionado em {dates}: {blocker description}
```

### Custom Topics

**Ask user:**
```
Há algum tópico adicional que você quer discutir?

Exemplos:
- Mudanças organizacionais
- Novo projeto ou iniciativa
- Situação específica que precisa abordar
- Feedback específico
- Pedido ou solicitação

Liste qualquer tópico extra (ou pule se não houver).
```

### Prioritization

**Ask user:**
```
Identificamos {N} tópicos para este 1:1:

{Lista numerada de todos os tópicos}

Normalmente temos ~30-45min de 1:1 efetivo.

Priorize os tópicos:
- Quais são CRÍTICOS (precisam ser discutidos)?
- Quais são IMPORTANTES (incluir se houver tempo)?
- Quais são OPCIONAIS (apenas se sobrar tempo)?

Reordene ou agrupe se necessário.
```

### Questions Preparation

For each topic, ask:
```
Para o tópico "{Tópico}", que perguntas específicas você quer fazer?

Exemplos de perguntas abertas:
- "Como você está se sentindo sobre X?"
- "O que você precisa de mim para avançar em Y?"
- "Qual sua visão sobre Z?"

Liste 2-3 perguntas para este tópico (ou pule para usar perguntas padrão).
```

---

## Phase 4: Document Creation

> [!warning] Vault Write Protocol Obrigatório
> Antes de qualquer `Write`: compilar rascunho completo do documento, exibir como preview no chat e aguardar aprovação. Ver **Vault Write Protocol** no CLAUDE.md para o protocolo completo. Uma seção rejeitada ou ajustada NÃO cancela as demais — atualizar só aquela e mostrar rascunho novamente.

**Goal:** Create comprehensive preparation document

### Document Path

**Determine path:**
- **First 1:1:** `/Certisign/07 - Reuniões/{Type}/{Nome}/1-1 {Nome} - Preparação {YYYY-MM-DD}.md`
  - Type = "Time e Pessoas" if liderado, "Stakeholders" otherwise
- **Recurring 1:1:** `/Certisign/07 - Reuniões/{Type}/{Nome}/1-1 {Nome} - {YYYY-MM-DD}.md`

**Check if directory exists:**
- If not, create: `/Certisign/07 - Reuniões/{Type}/{Nome}/`

### Document Template

#### For "Time (liderado)":

```markdown
---
title: 1:1 {Nome} - {DD/MM/YYYY}
tags:
  - reuniao
  - 1-1
  - time
  - {nome-lowercase}
date: {YYYY-MM-DD}
person: "[[{Nome}]]"
type: liderado
---

# 1:1 {Nome} - {DD/MM/YYYY}

**Tipo:** Liderado | **Último 1:1:** [[1-1 {Nome} - {date-anterior}]] | **Perfil:** [[{Nome}]]

---

## 📋 Contexto Recente

### Última Conversa ({DD/MM})

{Tópicos discutidos no último 1:1}

### Menções Recentes

{Agregado de daily notes - últimas 2 semanas}

- {DD/MM} - [[{daily}]]: {context}
- {DD/MM} - [[{daily}]]: {context}

### Projetos e Tarefas

**Projetos atuais:**
- [[Projeto 1]] - {status/contexto}
- [[Projeto 2]] - {status/contexto}

**Tarefas pendentes:**
- {Task 1} - Prazo: {deadline}
- {Task 2} - Prazo: {deadline}

---

## 🔄 Follow-ups do Último 1:1

| Follow-up | Responsável | Status | Notas |
|-----------|-------------|--------|-------|
| {Action 1} | [[{Nome}]] | ✅/⏳ | {Update if any} |
| {Action 2} | {Você} | ✅/⏳ | {Update if any} |

---

## 📝 Pauta

### 1. 👋 Check-in Pessoal {#checkin}

**Objetivo:** Entender como a pessoa está se sentindo

**Perguntas:**
- Como você está? Como foi a semana?
- Há algo pessoal que está te afetando que eu deveria saber?
- Nível de energia/motivação de 1-10?

**Notas:**
[Espaço para preencher durante]

---

### 2. {Tópico Prioritário 1} {#topico1}

**Contexto:** {Por que discutir - baseado na agregação}

**Objetivo:** {O que atingir com esta discussão}

**Perguntas:**
- {Pergunta 1}
- {Pergunta 2}
- {Pergunta 3}

**Documentos relacionados:** [[Doc1]], [[Doc2]]

**Notas:**
[Espaço para preencher durante]

---

### 3. {Tópico Prioritário 2} {#topico2}

**Contexto:** {Por que discutir}

**Objetivo:** {O que atingir}

**Perguntas:**
- {Pergunta 1}
- {Pergunta 2}

**Notas:**
[Espaço para preencher durante]

---

### 4. 🎯 Desenvolvimento e Carreira {#carreira}

**Áreas de desenvolvimento atuais:**
- {Área 1}
- {Área 2}

**Perguntas:**
- Como você sente que está progredindo em {área}?
- Há algo que eu possa fazer para apoiar seu desenvolvimento?
- Algum objetivo de carreira que quer discutir?

**Notas:**
[Espaço para preencher durante]

---

### 5. 🔁 Feedback {#feedback}

**Feedback para dar:**
{Se houver feedback específico preparado}

**Perguntas:**
- Há algo que eu possa fazer melhor como líder?
- Como está a dinâmica com o time/squad?
- Algum feedback específico que você quer compartilhar?

**Notas:**
[Espaço para preencher durante]

---

### 6. {Tópico Opcional N} {#topicoN}

{Se houver tempo}

**Notas:**
[Espaço para preencher durante]

---

## ✅ Ações Decididas

| Ação | Responsável | Prazo | Prioridade |
|------|-------------|-------|------------|
|      |             |       |            |

---

## 🎯 Principais Takeaways

[Resumir ao final do 1:1]

-
-
-

---

## 📅 Próximo 1:1

**Data sugerida:** {+2 weeks}
**Tópicos para acompanhar:**
- Follow-up das ações decididas
- {Tópico que precisa continuidade}

---

## 🔗 Links Relacionados

### Pessoa
- [[{Nome}]] - Perfil
- [[Squad {Squad}]] - Squad

### 1:1s Anteriores
- [[1-1 {Nome} - {date-1}]]
- [[1-1 {Nome} - {date-2}]]

### Documentos Mencionados
{Wikilinks para ADRs, projetos, docs relevantes}

---

**Preparado em:** {YYYY-MM-DD HH:mm} via `/1on1`
```

#### For "Stakeholder":

Use similar structure but adjust sections:

```markdown
---
title: 1:1 {Nome} - {DD/MM/YYYY}
tags:
  - reuniao
  - 1-1
  - stakeholder
  - {nome-lowercase}
date: {YYYY-MM-DD}
person: "[[{Nome}]]"
type: stakeholder
---

# 1:1 {Nome} - {DD/MM/YYYY}

**Tipo:** Stakeholder | **Último 1:1:** [[1-1 {Nome} - {date-anterior}]]

---

## 📋 Contexto Recente

{Similar to above}

---

## 🔄 Follow-ups e Solicitações

### Do Último 1:1

| Item | Status | Notas |
|------|--------|-------|
| {Item 1} | ✅/⏳ | {Update} |

### Solicitações Pendentes

| De/Para | Solicitação | Status | Prazo |
|---------|-------------|--------|-------|
| {Nome} → Você | {Request} | ⏳ | {Date} |
| Você → {Nome} | {Request} | ⏳ | {Date} |

---

## 📝 Pauta

### 1. 🎯 Alinhamento Estratégico {#alinhamento}

**Objetivo:** Alinhar visão e prioridades

**Tópicos:**
- {Tópico estratégico 1}
- {Tópico estratégico 2}

**Perguntas:**
- Qual sua visão sobre X?
- Como podemos alinhar Y com Z?
- Há mudanças de prioridade que devo saber?

**Notas:**

---

### 2. 📊 Status de Projetos/Demandas {#status}

**Projetos em andamento:**
- [[Projeto 1]] - Status: {status}
- [[Projeto 2]] - Status: {status}

**Perguntas:**
- Há alguma preocupação com prazos?
- Precisamos ajustar escopo ou recursos?
- Expectativas estão sendo atendidas?

**Notas:**

---

### 3. {Tópico Específico} {#topico-especifico}

**Contexto:**

**Objetivo:**

**Perguntas:**
-
-

**Notas:**

---

### 4. 🤝 Relacionamento e Colaboração {#colaboracao}

**Perguntas:**
- Como você sente que está a colaboração entre {área 1} e {área 2}?
- Há algo que possa melhorar na comunicação?
- Oportunidades de trabalho conjunto?

**Notas:**

---

## 📋 Decisões Tomadas

| Decisão | Impacto | Próximos Passos |
|---------|---------|-----------------|
|         |         |                 |

---

## ✅ Ações Decididas

| Ação | Responsável | Prazo | Prioridade |
|------|-------------|-------|------------|
|      |             |       |            |

---

## 🎯 Principais Takeaways

-
-
-

---

## 📅 Próximo 1:1

**Data sugerida:** {+1 month}
**Tópicos para acompanhar:**
-

---

## 🔗 Links Relacionados

### 1:1s Anteriores
- [[1-1 {Nome} - {date-1}]]
- [[1-1 {Nome} - {date-2}]]

### Documentos Mencionados
{Wikilinks}

---

**Preparado em:** {YYYY-MM-DD HH:mm} via `/1on1`
```

### Confirmation Message

```
✅ Preparação de 1:1 completa!

📄 Documento: [[1-1 {Nome} - {DD/MM}]]

📋 Resumo:
- Tipo: {Type}
- Follow-ups pendentes: {N}
- Tópicos na pauta: {M}
- Contexto: {K} menções recentes, {P} tarefas relacionadas

---

💡 Dicas:
- Revise o documento antes do 1:1
- Durante o 1:1, preencha as seções "Notas"
- Ao final, preencha "Ações Decididas" e "Takeaways"
- Depois do 1:1, use `/daily-review` ou `/daily` para trackear ações

{Se for liderado}
🎯 Lembre-se: 1:1 é o momento da pessoa, não seu.
Ouça mais do que fale, faça perguntas abertas.

{Se for stakeholder}
🎯 Foque em alinhamento e relacionamento, não apenas status.

Boa conversa! 🤝
```

---

## Edge Cases & Error Handling

### Edge Case 1: First 1:1 Ever (No History)

**Response:**
```
Este é o primeiro 1:1 com [[{Nome}]]!

Como não há histórico, vou focar em:
- Construir relacionamento inicial
- Entender contexto atual
- Estabelecer expectativas

{Se for liderado}
Sugiro incluir:
- Apresentação mútua
- Expectativas do 1:1
- Estilo de trabalho e comunicação
- Objetivos iniciais

{Se for stakeholder}
Sugiro incluir:
- Entender responsabilidades e áreas
- Alinhar expectativas de colaboração
- Identificar pontos de contato naturais
```

### Edge Case 2: No Recent Context

**Response:**
```
Não encontrei menções recentes a [[{Nome}]].

Isso pode significar:
- Pouco trabalho conjunto recentemente
- Oportunidade para reconectar
- Talvez seja hora de discutir colaboração

Sugiro foco em:
- Check-in mais profundo
- Oportunidades futuras
- Alinhamento estratégico
```

### Edge Case 3: Many Pending Follow-ups

**Warning:**
```
⚠️ Há {N} follow-ups pendentes do último 1:1.

Isso pode indicar:
- Sobrecarga de ambos os lados
- Itens que não eram realmente prioridade
- Falta de clareza em responsabilidades

Sugestão: Dedique tempo para revisar cada um e:
- Completar o que é rápido
- Cancelar o que não é mais relevante
- Re-priorizar o resto
```

### Edge Case 4: Very Recent Last 1:1 (<7 days)

**Question:**
```
O último 1:1 foi há apenas {N} dias ({DD/MM}).

Tem certeza que quer preparar outro agora?

Isso pode ser:
- 1:1 extraordinário por tópico urgente
- Erro de agendamento
- Mudança temporária de cadência

Confirma? Se sim, posso focar no que mudou desde então.
```

### Edge Case 5: Person Not Found

**Fallback:**
```
Não encontrei perfil ou histórico de 1:1s com "{Nome}".

Vou criar o primeiro documento. Algumas perguntas para personalizar:

1. Qual o cargo/role desta pessoa?
2. Em qual squad/área trabalha?
3. Há quanto tempo trabalham juntos?
4. Algum contexto importante que devo saber?
```

---

## Tools Used

- **Read** - Read previous 1:1s, person profile, daily notes, meeting notes
- **Write** - Create preparation document
- **Grep** - Search for person mentions across vault
- **Glob** - Find previous 1:1 files
- **AskUserQuestion** - Interactive topic identification
- **Bash** - Create directory if needed

---

## Integration with Other Skills

This skill integrates with:

- **`/daily`** - Can mention upcoming 1:1 in daily plan
- **`/daily-review`** - Can add follow-up actions from 1:1 to daily notes
- **Person profiles** - Reads from and can suggest updates to
- **Meeting notes** - Finds context from recent meetings

---

## Usage Examples

### Example 1: Recurring 1:1 with Direct Report

**User:** `/1on1`

**Skill:**
1. User selects "Maria" from list of people
2. Type: Liderado
3. Finds last 1:1 was 14 days ago
4. Aggregates: 2 pending follow-ups, 5 recent mentions, 1 blocker
5. Suggests topics: Check-in, Follow-ups, Project X discussion, Career talk
6. Creates structured document
7. User reviews before meeting

**Result:** Comprehensive prep with all context

### Example 2: First 1:1 with New Stakeholder

**User:** `/1on1`

**Skill:**
1. User types new name "João Silva"
2. Type: Stakeholder
3. No history found
4. Finds 2 mentions in recent meeting notes
5. Suggests first-meeting topics: Intro, Expectations, Collaboration points
6. Creates foundational document

**Result:** Structured first conversation

### Example 3: Ad-hoc 1:1 to Resolve Issue

**User:** `/1on1`

**Skill:**
1. User selects team member
2. Last 1:1 was recent (5 days ago)
3. Asks if this is special/urgent
4. User adds custom topic: "Production incident last week"
5. Creates focused document for specific issue

**Result:** Targeted preparation for important conversation

---

## Notes for Skill Executor

**IMPORTANT INSTRUCTIONS:**

1. **Context is king** - The more context you provide, the better the conversation
2. **Listen more than talk** - For liderados especially, questions > statements
3. **Track follow-ups rigorously** - Nothing kills trust like forgotten commitments
4. **Personalize by relationship type** - Liderado ≠ Stakeholder ≠ Par
5. **Check-in always first** - Especially for directs, start with how they are
6. **Leave space for notes** - Document is prep + note-taking tool
7. **Make it actionable** - Every 1:1 should end with clear actions
8. **Respect cadence** - Flag if 1:1s are too frequent/infrequent
9. **Create continuity** - Link to previous 1:1s, track progress
10. **Privacy matters** - 1:1 notes are sensitive, treat with care

**Success criteria:**
- Comprehensive context aggregated
- All pending follow-ups surfaced
- Topics prioritized and structured
- Questions prepared for each topic
- Document is ready for both prep and note-taking
- Clear next steps and actions tracking
- User feels fully prepared for meaningful conversation
