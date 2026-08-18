# Guia prático: engenharia de contexto em um banco (sem construir plataforma)

Este documento é o ponto de partida. O brief original ([brainstorming.md](brainstorming.md), tradução em [brainstorming.pt.md](brainstorming.pt.md)) descreve um programa de pesquisa de 14 seções e pede um relatório de 18 capítulos. **Não leia o brief como backlog de engenharia.** O erro mais caro seria começar um knowledge graph, um banco vetorial ou uma “memória de agente” do zero.

Aqui está o recorte: o que é o problema, o que já existe, o que instalar (quase nada), por onde começar em 30 dias, e o que deliberadamente não construir ainda.

---

## 1. Diagnóstico: dois problemas, nesta ordem

Isso **não** é “fazer o chat lembrar”. São dois problemas distintos.

```mermaid
flowchart LR
  sessao[Sessao IDE 2h] --> perda[Conhecimento some]
  perda --> proj[Memoria de projeto]
  proj --> org[Memoria organizacional]
  org --> ctx[Contexto minimo na proxima tarefa]
```

### Nível 1 — Sessão → memória de projeto

Um cientista de dados trabalha duas horas no Cursor, Claude Code, Codex ou VS Code. Humano + agente geram hipóteses, SQL, definições de target, decisões, alternativas rejeitadas, caveats, perguntas em aberto. Quase tudo vive só na janela de contexto e na memória de trabalho da pessoa. Amanhã o agente acorda amnésico.

O handoff ataca **só** isso:

```text
fim da sessão → /handoff → artefatos persistentes no Git
manhã seguinte → /resume → menor contexto suficiente para continuar
```

Se o nível 1 não existir em um projeto real, o nível 2 é fantasia.

### Nível 2 — Projeto → organização → contexto reutilizável

Vários times × vários projetos × várias sessões × vários agentes. O banco potencialmente possui um corpo grande de raciocínio, mas fragmentado: cabeças, chats, IDEs, notebooks, repos, Slack, docs, tickets, SQL, dashboards.

O valor **não** está em indexar conversas. Está em reusar *decisões, definições, SQL, falhas e caveats* de consignado, cartão, PD, cobrança — mesmo quando o projeto novo não é idêntico. Isso só faz sentido **depois** do nível 1 existir em 1–2 projetos.

### O detalhe que muda o desenho: conhecimento é temporal

```text
target = bad30 MOB6
        → ever30 MOB6
        → separar default do cliente, desligamento e não-repasse
          com riscos concorrentes
```

Guardar as três frases sem status cria contradição. O sistema precisa distinguir:

- verdade **atual** vs verdade **histórica**
- decisão **substituída** (`superseded`)
- data de vigência (`as_of`)
- proveniência (quem, em qual commit, com base em quê)
- conhecimento de **projeto** vs conhecimento da **instituição**

No MVP, Git + frontmatter resolve ~80% disso:

```yaml
status: current          # current | superseded | hypothesis
as_of: 2026-08-18
superseded_by: docs/knowledge/DEFINITIONS.md#ever30-mob6
owner: time-risco-consignado
scope: project           # project | organization
```

Grafo temporal (Graphiti/Zep) só se justifica quando houver dezenas de projetos e conflitos reais de “o que era verdade em março vs agora”. Antes disso é complexidade desnecessária.

---

## 2. Taxonomia mínima (o que capturar — e o que não)

Não capture “tudo que o modelo falou”. Capture tipos com dono, validade e política.

| Tipo | Exemplo | Política no MVP |
|---|---|---|
| Decisão + racional | “Usaremos MOB6 porque…” | ADR em `docs/decisions/`. Status `accepted` / `superseded`. Validação humana no commit. Não expira sozinho; marca-se como substituído. |
| Definição | “O que é bad30?” | `DEFINITIONS.md`. Sempre com `status` + `as_of`. Uma verdade atual por conceito. |
| Fato de dados | “Tabela X tem folha; leakage se juntar Y sem chave Z” | `DATA_SOURCES.md`. Ponteiro para tabela/script, **sem** dado de cliente. |
| Abordagem que falhou | “WOE em variáveis raras inflou AUC out-of-time” | `FAILED_APPROACHES.md`. Alta prioridade de recuperação — evita repetir erro. |
| Pergunta em aberto | “Turnover do empregador prediz default?” | `OPEN_QUESTIONS.md`. Expira ou vira hipótese/experimento. |
| Ponteiro a SQL/código | “Feature de histórico empregatício: `sql/emprego.sql`” | Caminho no repo, não dump. |
| Hipótese / experimento | “Testamos X, AUC Y, janela Z” | Só o resultado + caveat. Número sem janela/universo é lixo. |

**Não capturar automaticamente**

- transcrição inteira da sessão
- PII, CPF, contrato, nome de cliente, extrato
- “tudo que o agente afirmou” sem confirmação humana
- conhecimento gerado por modelo tratado como fato institucional
- política do banco inferida a partir de um projeto

Tipos diferentes **devem** ter políticas diferentes. Uma definição de target exige dono e revisão. Uma pergunta em aberto pode morrer em 30 dias sem dono. Um SQL é código versionado, não um parágrafo de wiki.

---

## 3. Mapa de camadas × ferramentas (o que cada uma resolve — e o que não)

Não instale um produto porque o brief cita o nome. Cada ferramenta resolve **uma camada**. Usar a camada errada é o modo clássico de gastar seis meses e continuar amnésico no dia seguinte.

| Camada do problema | Ferramenta já existente | O que resolve | O que **não** resolve |
|---|---|---|---|
| Instruções persistentes do agente | Cursor: [`AGENTS.md`](https://cursor.com/docs/rules) + [`.cursor/rules/*.mdc`](https://cursor.com/docs/rules). Claude Code: [`CLAUDE.md` + `/memory`](https://code.claude.com/docs/en/memory) | Convenções, onde está a verdade, o que o agente não pode inventar | Memória de time; histórico temporal; “o que decidimos em março” |
| Auto-memory de IDE | Claude Code auto-memory em `~/.claude/projects/.../memory/` | Notas locais que o agente escreve para si | **Não** é memória institucional. É da máquina. Não commitar como verdade do projeto. |
| Estado entre sessões | `HANDOFF.md` versionado + comandos `/handoff` e `/resume` | Continuidade amanhã de manhã | Busca entre projetos; grafo; RAG |
| Decisões | ADRs em Git ([MADR](https://adr.github.io/madr/) ou [Nygard](https://github.com/architecture-decision-record/architecture-decision-record)) | Racional, alternativas rejeitadas, histórico via commits | Recuperação semântica; injeção automática em outro repo |
| Verdade atual do projeto | `docs/knowledge/*.md` com frontmatter | Definições, fontes, falhas, perguntas | Catálogo corporativo de tabelas |
| Busca no projeto | `rg` / busca do Cursor | Achar o ADR e o SQL | Similaridade entre projetos |
| Wiki humana | Confluence / Notion (se o banco já tiver) | Leitura humana, atas, comunicados | Fonte da verdade para o agente — a menos que o conteúdo canônico esteja no Git |
| Catálogo de dados | DataHub / OpenMetadata **se já existir** | Onde está a tabela, owner, lineage técnico | Definição de target, racional de modelagem, o que falhou |
| Memória de agente (produto) | Mem0, Letta, LangMem | Recall de conversa / estado de um agente | Memória **auditável de banco**. Extração automática mistura fato e alucinação |
| Grafo temporal | Graphiti / Zep | `valid_at` / `invalid_at`; “o que era verdade em t” | Não substitui curadoria. Infra pesada (grafo DB). Overkill no dia 1 |
| RAG / GraphRAG | LlamaIndex, Microsoft GraphRAG, vector DB | Recuperar trechos parecidos | Autoridade, vigência, permissão, “não use target antigo” |

**Instalar agora:** nada além do que você já usa — Cursor e/ou Claude Code, e Git. Sem `pip install`, sem Neo4j, sem embeddings, sem treinar modelo.

**Usar como referência, não como stack do dia 1:** Mem0, Graphiti/Zep, Letta, LangMem, GraphRAG. Comprar memória de agente só faria sentido *depois*, e mesmo assim como retrieval **sobre artefatos já curados** — nunca como fonte da verdade.

---

## 4. O que NÃO fazer agora

| Tentação do brief | Por que adiar |
|---|---|
| Vector DB + RAG corporativo | Indexa lixo e alucinação com a mesma confiança que fato validado |
| Knowledge graph / Graphiti / Zep | Útil para validade temporal em escala; hoje o Git já versiona |
| Mem0 / Letta / LangMem | Memória de *agente pessoal*, não memória institucional auditável |
| Captura automática de toda sessão | Sigilo bancário, PII, mudança de comportamento, lixo institucional |
| Plataforma “organizational memory” | O ativo estratégico é o **corpus de decisões/definições/SQL**, não o banco vetorial |
| Assumir que toda conversa vira memória permanente | Viola retenção, exclusão, permissão e o princípio de validação humana |

O brief pergunta *build vs buy*. A resposta honesta para os primeiros 30–90 dias: **nem construir nem comprar plataforma**. Montar o corpus no Git. O LLM e o vector DB são commodities; o que o banco não consegue recomprar é o conjunto curado de decisões, targets, SQL e falhas com proveniência.

---

## 5. Setup zero-install (MVP do nível 1)

Faça isso **em um** repositório de um projeto real (ex.: risco de consignado). Não crie um repo paralelo de “plataforma de conhecimento”.

### Árvore

```text
projeto/
├── AGENTS.md                          # instruções do agente (canônico)
├── CLAUDE.md                          # só se usar Claude Code; aponta para AGENTS.md
├── HANDOFF.md                         # estado da sessão atual
├── .cursor/
│   ├── rules/
│   │   └── knowledge.mdc              # não inventar target; não commitar PII
│   └── commands/
│       ├── handoff.md                 # /handoff
│       └── resume.md                  # /resume
└── docs/
    ├── decisions/
    │   ├── README.md                  # índice + status
    │   ├── 0001-usar-adrs.md
    │   └── 0002-target-ever30-mob6.md
    └── knowledge/
        ├── DEFINITIONS.md
        ├── DATA_SOURCES.md
        ├── FAILED_APPROACHES.md
        └── OPEN_QUESTIONS.md
```

### `AGENTS.md` — o que precisa ter

- stack e comandos do projeto
- **onde está a verdade:** `docs/knowledge/` e `docs/decisions/`
- regra: não inventar definição de target; se não estiver em `DEFINITIONS.md` com `status: current`, perguntar
- regra: não gravar PII, dado de cliente, segredo, senha
- regra: extração de sessão é rascunho até o humano commitar
- regra: conhecimento de projeto não vira política do banco sem dono explícito (`scope: organization`)

Documentação: [Cursor Rules / AGENTS.md](https://cursor.com/docs/rules).

### `.cursor/rules/knowledge.mdc`

Use frontmatter para aplicar sempre, ou só em `docs/**` e `*.sql`:

```mdc
---
description: Regras de conhecimento do projeto — target, PII, validação
alwaysApply: true
---
- Definições de target, janela e universo só existem em docs/knowledge/DEFINITIONS.md.
- Não trate output do modelo como fato institucional.
- Não escreva PII nem dado de cliente em Markdown.
- Ao mudar uma definição, marque a anterior como superseded e aponte superseded_by.
```

### `HANDOFF.md` — o que `/handoff` extrai

Só isto, nada de transcrição:

1. Objetivo da sessão (1–3 frases)
2. Decisões tomadas hoje (e se merecem ADR)
3. Definições criadas ou alteradas
4. SQL / arquivos relevantes (caminhos)
5. Abordagens que falharam e por quê
6. Perguntas em aberto
7. Próximo passo concreto
8. O que **não** foi resolvido (para não fingir certeza)

O agente **propõe** o diff; o humano revisa e commita. Sem commit, não é memória de projeto.

### `/resume` — o que recuperar

Não reler o chat. Ler, nesta ordem, até caber no orçamento de contexto:

1. `HANDOFF.md` (estado)
2. `DEFINITIONS.md` com `status: current`
3. ADRs `accepted` tocados pelo próximo passo
4. Entradas relevantes de `FAILED_APPROACHES.md` e `DATA_SOURCES.md`
5. Arquivos de código/SQL citados no handoff

Objetivo: **o menor contexto de mais alta qualidade**, não “tudo que sabemos”.

### Template de definição

```markdown
## ever30 MOB6
status: current
as_of: 2026-08-18
scope: project
owner: time-risco-consignado
supersedes: bad30-mob6
---
Inadimplência em qualquer momento nos 6 primeiros MOB, atraso ≥ 30 dias.
Universo: contratos originados em ...
Caveat: não misturar com desligamento / não-repasse.
```

### Template de ADR (Nygard, o mais curto)

```markdown
# 0002. Usar ever30 MOB6 como target
Data: 2026-08-18
Status: accepted
Contexto: bad30 pontual subestimava contas que curavam e reincidiam.
Decisão: ever30 na janela MOB6.
Consequências: quebra comparação com o modelo anterior; precisa de backfill.
Alternativas rejeitadas: bad30 MOB6 (subestima); MOB12 (pouca safras).
```

Quando a decisão mudar, **não apague**. Mude `Status: superseded` e aponte o ADR novo. O Git guarda o restante.

### Comandos Cursor

Arquivos em `.cursor/commands/` viram comandos no chat (`/handoff`, `/resume`). O conteúdo é o prompt: o que extrair, para quais arquivos escrever, e a obrigação de esperar confirmação humana. Não é um serviço. Não há processo rodando.

Se o time também usa Claude Code: `CLAUDE.md` com `@AGENTS.md` (ou o equivalente de import). Auto-memory permanece local; o time lê o Git.

---

## 6. Governança bancária já no MVP (simples, não um programa de compliance)

- Nada de dado de cliente nos Markdown. Se o SQL precisa de filtro, o filtro vive no código; o knowledge aponta o arquivo.
- Extração do agente = rascunho. Memória de projeto = commit com autor humano.
- `scope: project` é o default. `scope: organization` exige dono nomeado (risco, jurídico, dados).
- Retenção: o Git já audita. Se um arquivo não deveria ter existido (PII vazou), delete + commit + tratar o histórico com o processo de segurança do banco — não “a plataforma apaga sozinha”.
- Alucinação: nunca promover texto do modelo a ADR/`DEFINITIONS.md` sem revisão. O modo de falha nº 1 de RAG corporativo é institucionalizar alucinação.

Isso **não** substitui política de sigilo, DLP ou classificação da informação. Só impede o MVP de nascer incompatível com elas.

---

## 7. Checklist de 30 dias vs o que não construir no primeiro ano

### 30 dias — um projeto, nível 1

- [ ] `AGENTS.md` no repo do projeto real
- [ ] `docs/decisions/` com o primeiro ADR (por que ADRs) e o ADR do target atual
- [ ] `docs/knowledge/` com os quatro arquivos, mesmo que curtos
- [ ] `HANDOFF.md` + comandos `/handoff` e `/resume`
- [ ] regra de PII / “não inventar target”
- [ ] usar o loop **fim do dia /handoff → commit → manhã /resume** por pelo menos duas semanas
- [ ] critério de saída: você retoma em menos de 5 minutos; um colega acha a definição de target sem te perguntar

Nada de: vector DB, grafo, MCP de memória, captura de Slack, indexar Confluence, treinar modelo.

### 90 dias — só se o MVP funcionou

- O mesmo padrão em 2–3 repos do time
- Índice humano (uma página) do que é `current` em cada projeto
- Busca ainda é texto (`rg` / busca da IDE / busca git do banco, se existir)
- Donos nomeados para definições que cruzam projetos (target, universo, leakage conhecido)

### 1 ano — arquitetura a *preparar*, não a construir agora

- Corpus curado em Git como fonte da verdade
- Integração **posterior** com catálogo de dados já existente (DataHub/OpenMetadata), só como ponteiro
- Retrieval (RAG ou grafo) **somente** sobre artefatos curados, com filtro de `status`, `as_of`, permissão e `scope`
- Critérios de promoção para estágio 4+: evidência de reuso real (alguém evitou um erro lendo `FAILED_APPROACHES`) **e** dono de governança

### Deliberadamente NÃO construir no primeiro ano (salvo evidência forte)

- plataforma de memória organizacional
- ingestão automática de todas as sessões de IDE / Slack / e-mail
- grafo de conhecimento como sistema de registro
- agente que injeta sozinho “7 conclusões institucionais” no início de todo projeto
- fine-tune / treino de modelo sobre chats internos

---

## 8. Estágios e critérios de promoção

Conteste a escada “1→6” do brief: os estágios 5 e 6 não são destino obrigatório. Muitos times saudáveis param no 3.

| Estágio | O que é | Valor | Complexidade | Infra | Governança | Falha típica | Sair daqui quando |
|---|---|---|---|---|---|---|---|
| 1 | Handoff individual | Continuidade no dia seguinte | Baixa | Git + Markdown | Revisão no commit | Arquivo vira diário irrelevante | `/resume` funciona 2 semanas |
| 2 | Memória de projeto | Colega retoma sem a pessoa | Baixa | Mesmos arquivos, hábito de time | Dono por arquivo | Ninguém atualiza `status` | Onboarding interno sem call de 1h |
| 3 | Busca no histórico do projeto | Achar o SQL e o ADR | Baixa | `rg` / busca IDE | Nada novo | Documentação excessiva | Busca acha a verdade atual, não as 3 versões misturadas |
| 4 | Retrieval entre projetos | Reuso de falhas e targets | Média | Índice interno já existente, ou busca org | Permissão entre times; `scope` | Projeto parecido, contexto errado (cartão ≠ consignado) | Alguém reusou conhecimento de outro repo com dono |
| 5 | Grafo organizacional | “O que era verdade em t” em escala | Alta | Graphiti/Zep + grafo DB + ETL | Proveniência, conflito, PII | Grafo cheio de extração automática | Conflitos temporais reais e frequentes |
| 6 | Injeção automática no agente | Contexto institucional no start | Alta | Retrieval + políticas + eval | Quase um produto interno | Agente reforça erro antigo com autoridade | Retrieval medido (precisão, stale rate) |

Não pule do 1 para o 5 porque um paper de 2025 falou em grafo temporal.

---

## 9. Construção de contexto (algoritmo prático, sem plataforma)

Objetivo: **não** “dar ao modelo tudo que sabemos”.

Para a tarefa atual:

1. **Filtrar no tempo:** só `status: current`, salvo a pergunta ser histórica (“por que abandonamos bad30?”).
2. **Filtrar por tarefa:** target/definição se for modelagem; `DATA_SOURCES` + SQL se for feature; `FAILED_APPROACHES` se for “vamos tentar X”.
3. **Autoridade:** ADR `accepted` > knowledge curado > HANDOFF do dia > chat antigo > wiki.
4. **Proveniência:** se não tem `owner` / commit / fonte, trata como hipótese.
5. **Orçamento:** HANDOFF + definições current + 1–2 ADRs + arquivos citados. Se não couber, sumarizar HANDOFF, não as definições.
6. **Não** recuperar projeto “parecido” por embedding sem um humano confirmar que o universo/produto é o mesmo.

Isso é o que `/resume` deve fazer. Semantic retrieval, reranking e GraphRAG são otimizações do estágio 4+, não pré-requisito.

---

## 10. Exemplo bancário: o que entregar a um DS novo em consignado

Times já trabalharam em consignado, pessoal, cartão, underwriting, cobrança, risco do empregador, fraude, PD, pricing, provisionamento. Um DS novo começa risco de consignado.

**Entregar (contexto mínimo):**

- definição **atual** de target e universo (`DEFINITIONS.md`)
- ADR que substituiu bad30, com racional e o que quebra na comparação
- 2–3 problemas conhecidos de leakage / chaves ruins (`DATA_SOURCES.md`)
- SQL canônico de histórico empregatício (caminho no repo)
- 2 abordagens que falharam (e o motivo, não só o nome do método)
- 3 perguntas em aberto do time
- nomes dos donos das decisões (não um dump de Slack)

**Não entregar:**

- todos os notebooks de cartão porque “também é crédito”
- transcrições de IDE
- performance de modelo antigo sem janela, safra e definição de target
- paper genérico de PD sem ligação com o universo atual
- “o banco usa ever30” como se fosse política, se o `scope` ainda é project

Esse pacote cabe em alguns Markdown. Um RAG sobre 4 anos de Confluence **não** produz esse pacote; produz trechos parecidos.

---

## 11. KPIs leves (para saber se o hábito funciona)

Não monte um dashboard. Meça no time, de forma tosca e honesta:

| KPI | Como olhar | Sinal bom |
|---|---|---|
| Tempo-até-contexto | Minutos até `/resume` deixar o agente útil | < 5 min |
| Colega acha o target sozinho | Sim/não | Sim, no arquivo current |
| Conhecimento stale | Definições `current` que o time sabe que estão erradas | ~0 |
| Erro repetido | Alguém refez uma abordagem já em `FAILED_APPROACHES` | Cai depois do estágio 2 |
| Utilidade do handoff | O DS apaga metade do que o agente extraiu? | Extração curta, pouca tesoura |

ROI, nesta fase, é ciclo mais curto e menos “me explica o target de novo”. Não invente business case de plataforma antes disso.

---

## 12. Modos de falha (e mitigação no Git, não em produto)

| Risco | Mitigação prática |
|---|---|
| Acúmulo de lixo | Handoff curto; o que não virou ADR/definição em 14 dias sai ou vira pergunta |
| Conhecimento institucional alucinado | Humano commita; modelo não grava fato sozinho |
| Informação obsoleta | `status` + `as_of`; `/resume` ignora `superseded` |
| Fatos contraditórios | Uma entrada `current` por conceito; ADR novo supersede o antigo |
| Documentação excessiva | Proibir diário de sessão; só os tipos da taxonomia mínima |
| Vigilância / mudança de comportamento | Sem captura automática de chat; opt-in por comando `/handoff` |
| Vazamento de permissão / sigilo entre projetos | Default `scope: project`; nada de PII; sem índice cruzado no dia 1 |
| Sobrecarga de contexto | Algoritmo da seção 9; não colar o repo inteiro |
| Projeto superficialmente semelhante | Proibir retrieval cruzado sem dono confirmar produto/universo |
| Sumário que perde nuance | Preferir ADR e definição aos resumos de chat |
| Agente reforça erro antigo | `FAILED_APPROACHES` no `/resume`; autoridade só para `accepted` + `current` |

---

## 13. Apêndice: como ler o brief original

O relatório de 18 capítulos pedido em [brainstorming.pt.md](brainstorming.pt.md) continua válido como **pesquisa**. Não é um plano de implementação. Distinga afirmações:

**Prática estabelecida**

- ADRs em Markdown no Git
- definições canônicas versionadas
- `AGENTS.md` / regras de IDE como instrução persistente
- catálogos de dados (DataHub etc.) para *tabelas*, não para racional de modelo
- não transformar toda conversa em memória permanente num banco regulado

**Prática emergente (2026)**

- auto-memory de Claude Code / memória de IDE (local, não institucional)
- comandos `/handoff` e `/resume` como hábito de agente
- `AGENTS.md` como padrão cruzado (Cursor, Codex, Copilot)
- produtos de memória de agente (Mem0, Letta, Zep/Graphiti) — maduros para *agente*, imaturos como sistema de registro bancário

**Pesquisa experimental**

- grafos de conhecimento temporais / bitemporais como memória de agente ([Graphiti, arXiv:2501.13956](https://arxiv.org/abs/2501.13956))
- GraphRAG como recuperação corporativa
- event sourcing de “todo raciocínio da sessão”

**Especulação**

- o agente que, ao abrir um projeto, diz sozinho: “três times investigaram; sete conclusões; duas falhas; regras atuais; datasets; pessoas; quatro perguntas”
- infraestrutura de conhecimento organizacional tão ubíqua quanto warehouse e Git **já no próximo ano**

Resposta direta à pergunta final do brief:

> Se eu fosse responsável por introduzir engenharia de contexto organizacional em um banco hoje, o que construir em 30 dias, que arquitetura preparar para o próximo ano, e o que deliberadamente **não** construir ainda?

- **30 dias:** o setup da seção 5 em **um** projeto real. Zero plataforma.
- **Próximo ano:** o mesmo padrão em poucos repos, donos, `status`/`scope`, e *preparar* retrieval só sobre corpus curado + catálogo de dados já existente.
- **Não construir ainda:** vector DB corporativo, grafo como fonte da verdade, captura automática de sessões, memória de agente como sistema de registro, treino de modelo.

Comece amanhã no repo em que você já trabalha. O brief serve para não perder o mapa; este guia serve para não construir o mapa inteiro antes da primeira estrada.
