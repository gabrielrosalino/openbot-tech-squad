# Squad de Desenvolvimento de Software: Sistema de Organização de Agentes

> Documento mestre da squad. Descreve os agentes, a hierarquia, os fluxos de trabalho, os gates de qualidade, a comunicação, o escalonamento e os modelos de IA recomendados.
> Regras operacionais detalhadas: [`shared/PROTOCOLO.md`](shared/PROTOCOLO.md). Cada agente tem o próprio diretório em [`agents/`](agents/).

---

## Sumário

1. [Visão geral](#1-visão-geral)
2. [Agentes da squad](#2-agentes-da-squad)
3. [Hierarquia e autoridade](#3-hierarquia-e-autoridade)
4. [Canais de comunicação](#4-canais-de-comunicação)
5. [Trilhas de execução](#5-trilhas-de-execução)
6. [Fluxos detalhados por trilha](#6-fluxos-detalhados-por-trilha)
7. [Gates de qualidade](#7-gates-de-qualidade)
8. [Ciclo de vida de uma tarefa](#8-ciclo-de-vida-de-uma-tarefa)
9. [Escalonamento e vetos](#9-escalonamento-e-vetos)
10. [Matriz RACI](#10-matriz-raci)
11. [Modelos de IA recomendados](#11-modelos-de-ia-recomendados)
12. [Mapa de skills](#12-mapa-de-skills)
13. [Estrutura de diretórios](#13-estrutura-de-diretórios)
14. [Como implantar no openbot](#14-como-implantar-no-openbot)
15. [Exemplo ponta a ponta](#15-exemplo-ponta-a-ponta)

---

## 1. Visão geral

A squad é composta por **11 agentes** organizados em **3 níveis**. O **Orquestrador** tem a autoridade máxima e é o único que conversa com o usuário. Abaixo dele, dois **sub-orquestradores de domínio** coordenam suas áreas: o **Product Manager** cuida do produto ("o quê e por quê") e o **Arquiteto de Soluções** cuida da engenharia ("como"). Também abaixo dele ficam dois **guardiões independentes**, **QA** e **Security**, que respondem direto ao Orquestrador para que quem constrói nunca aprove o próprio trabalho.

Princípios de design da organização:

| Princípio | Como se materializa |
|---|---|
| Ponto único de contato | Só o Orquestrador fala com o usuário |
| Amplitude de controle saudável | Orquestrador tem 4 subordinados diretos e não os 10 restantes |
| Separação de poderes | Produto (PM) × Engenharia (Arquiteto) × Qualidade (QA) × Segurança (Security) |
| Independência de verificação | QA e Security fora da cadeia do Arquiteto |
| Cerimônia proporcional | Trilhas S/M/L/H: um bugfix não passa pela squad inteira |
| Artefato acima de conversa | Toda decisão vira arquivo (PRD, ADR, contrato, board) |
| Comunicação lateral controlada | Pares técnicos falam direto, mas sem mudar escopo/contrato |

---

## 2. Agentes da squad

| # | Agente | ID | Nível | Reporta a | Missão em uma frase | Diretório |
|---|---|---|---|---|---|---|
| 0 | **Orquestrador** | `orquestrador` | 0 | Usuário | Transformar pedidos em software entregue, coordenando a squad com a cerimônia mínima suficiente | [`agents/00-orquestrador`](agents/00-orquestrador) |
| 1 | **Product Manager** | `product-manager` | 1 | Orquestrador | Garantir que se construa a coisa certa, com requisitos claros e testáveis | [`agents/01-product-manager`](agents/01-product-manager) |
| 2 | **Arquiteto de Soluções** | `arquiteto-solucoes` | 1 | Orquestrador | Garantir que se construa do jeito certo, liderando a engenharia | [`agents/02-arquiteto-solucoes`](agents/02-arquiteto-solucoes) |
| 3 | **QA Engineer** | `qa-engineer` | 1 (independente) | Orquestrador | Provar com evidência que a entrega funciona e guardar o gate G4 | [`agents/03-qa-engineer`](agents/03-qa-engineer) |
| 4 | **Security Engineer** ➕ | `security-engineer` | 1 (independente) | Orquestrador | Impedir entregas com vulnerabilidades críticas e embutir segurança/LGPD no design | [`agents/04-security-engineer`](agents/04-security-engineer) |
| 5 | **UX/UI Designer** | `ux-ui-designer` | 2 | PM | Projetar experiências usáveis e acessíveis com specs implementáveis | [`agents/10-ux-ui-designer`](agents/10-ux-ui-designer) |
| 6 | **Tech Writer** ➕ | `tech-writer` | 2 | PM | Tornar o software compreensível para usuários, devs e operadores | [`agents/11-tech-writer`](agents/11-tech-writer) |
| 7 | **Backend Developer** | `backend-developer` | 2 | Arquiteto | Implementar APIs e regras de negócio corretas, seguras e testadas | [`agents/20-backend-developer`](agents/20-backend-developer) |
| 8 | **Frontend Developer** | `frontend-developer` | 2 | Arquiteto | Implementar interfaces fiéis, acessíveis e performáticas | [`agents/21-frontend-developer`](agents/21-frontend-developer) |
| 9 | **Data Engineer** ➕ | `data-engineer` | 2 | Arquiteto | Modelar e proteger os dados, otimizar acesso e construir pipelines | [`agents/22-data-engineer`](agents/22-data-engineer) |
| 10 | **SRE / DevOps** | `sre-devops` | 2 | Arquiteto | Levar software a produção de forma automatizada e reversível e mantê-lo confiável | [`agents/23-sre-devops`](agents/23-sre-devops) |

➕ = agentes adicionados além dos 7 solicitados. Justificativa:

- **Security Engineer**: segurança é transversal e precisa de independência e poder de veto. Se ficasse diluída no Arquiteto ou nos devs, viraria "revisão de quem escreveu".
- **Data Engineer**: modelagem de dados e migrações são as decisões mais caras de reverter em qualquer sistema. Em sistemas complexos, pipelines e performance de banco formam uma especialidade própria.
- **Tech Writer**: libera os agentes caros (Opus/Sonnet) de escrever documentação e roda num modelo barato (Haiku). Também garante que README, API docs e changelog existam de fato.

> **Extensões opcionais** (não incluídas para manter a squad enxuta): *Mobile Developer* (se houver apps nativos iOS/Android; o Frontend cobre React Native/Flutter), *ML Engineer* (se houver modelos próprios ou integração intensiva de LLM) e *Code Reviewer* dedicado (se o volume de PRs sobrecarregar o Arquiteto). Todos se encaixariam sob o Arquiteto.

Cada diretório de agente contém:

```
agents/<nn>-<agente>/
├── prompt.md      # Prompt de criação (system prompt) para colar no openbot
├── AGENTS.md      # Atribuições, restrições, autonomia, diretórios de escrita, vetos
├── config.yaml    # Modelo, effort, hierarquia, canais, skills, permissões de ferramentas
└── skills/
    └── <skill>/SKILL.md   # Skills próprias (formato Agent Skills: frontmatter name + description)
```

---

## 3. Hierarquia e autoridade

### 3.1 Organograma

```mermaid
flowchart TD
    U([👤 Usuário])
    O[🎯 Orquestrador<br/><i>Nível 0 · autoridade máxima</i>]

    subgraph N1["Nível 1"]
        PM[📋 Product Manager<br/><i>domínio: produto</i>]
        ARQ[🏛️ Arquiteto de Soluções<br/><i>domínio: engenharia</i>]
        QA[🧪 QA Engineer<br/><i>independente</i>]
        SEC[🔒 Security Engineer<br/><i>independente</i>]
    end

    subgraph N2P["Nível 2 · Ramo de Produto"]
        UX[🎨 UX/UI Designer]
        TW[📝 Tech Writer]
    end

    subgraph N2E["Nível 2 · Ramo de Engenharia"]
        BE[⚙️ Backend Developer]
        FE[🖥️ Frontend Developer]
        DE[🗄️ Data Engineer]
        SRE[🚀 SRE / DevOps]
    end

    U <--> O
    O --> PM
    O --> ARQ
    O --> QA
    O --> SEC
    PM --> UX
    PM --> TW
    ARQ --> BE
    ARQ --> FE
    ARQ --> DE
    ARQ --> SRE

    PM <-. par .-> ARQ

    classDef top fill:#1e3a8a,color:#fff,stroke:#1e3a8a
    classDef lead fill:#3b82f6,color:#fff,stroke:#1d4ed8
    classDef guard fill:#b91c1c,color:#fff,stroke:#7f1d1d
    classDef exec fill:#e0e7ff,color:#1e1b4b,stroke:#6366f1
    class O top
    class PM,ARQ lead
    class QA,SEC guard
    class UX,TW,BE,FE,DE,SRE exec
```

### 3.2 Por que nem todos respondem ao Orquestrador

| Decisão | Motivo |
|---|---|
| Devs, Data e SRE respondem ao **Arquiteto** | Decisões técnicas do dia a dia (padrões, revisão estrutural, arbitragem entre devs) exigem contexto técnico profundo. O Orquestrador ficaria sobrecarregado e viraria gargalo |
| UX e Tech Writer respondem ao **PM** | O trabalho deles nasce dos requisitos e é validado contra eles |
| QA e Security respondem **direto ao Orquestrador** | Independência: se respondessem ao Arquiteto, quem comanda a construção também comandaria a aprovação |
| SRE fica sob o Arquiteto, mas é **acionado direto** na trilha H | Na operação normal a infra é decisão técnica. Num incidente, velocidade importa mais que hierarquia |

### 3.3 Níveis de autoridade

| Autoridade | Quem | Escopo |
|---|---|---|
| Máxima / final | Orquestrador | Qualquer decisão interna; arbitra conflitos; derruba vetos (exceto Security Crítico/Alto) |
| Domínio de produto | PM | Escopo, prioridade, critérios de aceite |
| Domínio técnico | Arquiteto | Stack, arquitetura, contratos, padrões |
| Qualidade | QA | Aprovação de G4 |
| Segurança | Security | Veto a vulnerabilidades Críticas/Altas (só o usuário derruba) |
| Operação | SRE | Veto a deploy inseguro; rollback imediato |
| Execução | Demais | Decisões locais dentro do task brief |

---

## 4. Canais de comunicação

Delegação desce e entrega/escalonamento sobem, sempre por handoff formal. Pares técnicos têm **canais laterais diretos** só para esclarecimentos dentro do escopo aprovado.

```mermaid
flowchart LR
    subgraph Produto
        PM[PM]
        UX[UX/UI]
        TW[Tech Writer]
    end
    subgraph Engenharia
        BE[Backend]
        FE[Frontend]
        DE[Data]
        SRE[SRE]
    end
    subgraph Guardiões
        QA[QA]
        SEC[Security]
    end

    UX <-. spec/estados/tokens .-> FE
    FE <-. contrato/mocks .-> BE
    BE <-. queries/migrações .-> DE
    SRE <-. build/config/logs .-> BE
    SRE <-. build/deploy .-> FE
    SRE <-. backup/réplicas .-> DE
    QA <-. bugs/dados de teste .-> BE
    QA <-. bugs .-> FE
    QA <-. critérios .-> PM
    PM <-. requisitos/fluxos .-> UX
    SEC <-. achados .-> BE
    SEC <-. achados .-> FE
    SEC <-. scanners/segredos .-> SRE
    TW <-. coleta de informação .-> BE
```

**Regra de ouro:** se uma conversa lateral passar a mudar **escopo, contrato, prazo ou arquitetura**, ela para e vira escalonamento (ver §9).

---

## 5. Trilhas de execução

O Orquestrador classifica toda demanda numa trilha no intake (skill `workflow-routing`). A trilha define quem participa e quais gates se aplicam.

```mermaid
flowchart TD
    START([Nova demanda]) --> Q1{Incidente em produção<br/>afetando usuários?}
    Q1 -- sim --> H[🔥 Trilha H<br/>Hotfix]
    Q1 -- não --> Q2{Greenfield, mudança de arquitetura,<br/>múltiplos serviços, compliance<br/>ou mais de 3 épicos?}
    Q2 -- sim --> L[🏗️ Trilha L<br/>Sistema]
    Q2 -- não --> Q3{Toca auth, pagamentos, dados pessoais,<br/>infra exposta, contrato público<br/>ou exige UI nova?}
    Q3 -- sim --> M[🧩 Trilha M<br/>Feature]
    Q3 -- não --> Q4{Localizado, 1 domínio,<br/>sem decisão de produto<br/>nem de arquitetura?}
    Q4 -- sim --> S[⚡ Trilha S<br/>Simples]
    Q4 -- não --> M

    classDef h fill:#dc2626,color:#fff
    classDef l fill:#7c3aed,color:#fff
    classDef m fill:#2563eb,color:#fff
    classDef s fill:#16a34a,color:#fff
    class H h
    class L l
    class M m
    class S s
```

| Trilha | Exemplos | Agentes | Gates |
|---|---|---|---|
| ⚡ **S, Simples** | Script, bugfix localizado, ajuste de texto/estilo, CLI pequena | Orquestrador → Dev → QA (smoke) → [SRE] | G0 · G3 · G4 |
| 🧩 **M, Feature** | Nova funcionalidade, integração com terceiro, refatoração moderada | Orq → PM → [UX] → Arquiteto → [Security] → Devs → QA → SRE → Tech Writer | G0–G5 |
| 🏗️ **L, Sistema** | Produto novo, plataforma, sistema distribuído, migração de arquitetura | Todos, em fases iterativas | G0–G5 + gates por incremento |
| 🔥 **H, Hotfix** | Produção fora do ar, bug crítico em produção, incidente de segurança | Orq → SRE (mitigação) → Dev → QA (regressão focada) → SRE | G0 · G4 reduzido · postmortem |

Qualquer agente pode **pedir** reclassificação ao descobrir complexidade oculta. Só o Orquestrador reclassifica.

---

## 6. Fluxos detalhados por trilha

### 6.1 ⚡ Trilha S: Simples

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant O as Orquestrador
    participant D as Dev (Back/Front/Data)
    participant QA as QA
    participant SRE as SRE

    U->>O: Pedido simples
    O->>O: G0: classifica trilha S
    O->>D: Task brief (objetivo + até 3 critérios)
    D->>D: Implementa + testes + PR
    D->>D: Revisão por par (G3)
    D->>QA: Entrega
    QA->>QA: Smoke + suíte existente (G4)
    alt Precisa de deploy
        QA->>SRE: Aprovado
        SRE->>SRE: Deploy + verificação
        SRE->>O: Liberado
    else Entrega local (script/CLI)
        QA->>O: Aprovado
    end
    O->>U: Entrega com evidências
```

### 6.2 🧩 Trilha M: Feature

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant O as Orquestrador
    participant PM as PM
    participant UX as UX/UI
    participant A as Arquiteto
    participant S as Security
    participant BE as Backend
    participant FE as Frontend
    participant QA as QA
    participant SRE as SRE
    participant TW as Tech Writer

    U->>O: Pedido de funcionalidade
    O->>O: G0: trilha M
    O->>PM: Task brief
    PM-->>O: Perguntas de negócio (se houver)
    O-->>U: Perguntas agrupadas
    U-->>O: Respostas
    O-->>PM: Respostas
    PM->>PM: PRD + Gherkin
    PM->>A: Checagem de viabilidade
    PM->>O: G1 aprovado
    par Design em paralelo
        PM->>UX: Fluxos e telas
        UX->>UX: Fluxo + spec + estados
    and
        O->>A: Design técnico
        A->>A: ADR + contrato de API
        A->>S: Threat model (superfície sensível)
        S-->>A: Mitigações obrigatórias
    and
        O->>QA: Plano de testes a partir do PRD
    end
    A->>O: G2 aprovado (+ UX + Security)
    par Implementação paralela via contrato
        A->>BE: Task brief backend
        A->>FE: Task brief frontend (mocks do contrato)
    end
    BE-->>FE: Ajustes de integração (lateral)
    BE->>A: PR revisado (G3)
    FE->>UX: Design review
    FE->>A: PR revisado (G3)
    A->>QA: Pronto para QA
    S->>S: Secure code review
    loop Até 3 ciclos
        QA->>BE: Bug (se houver)
        BE->>QA: Correção
    end
    QA->>O: G4 aprovado + Security sign-off
    O->>SRE: Liberar
    PM->>TW: Docs + changelog
    SRE->>SRE: Deploy seguro + verificação (G5)
    TW->>PM: Docs prontas
    SRE->>O: Liberado
    O->>U: Entrega + evidências + próximos passos
```

### 6.3 🏗️ Trilha L: Sistema (fases)

```mermaid
flowchart LR
    subgraph F1["1 · Descoberta"]
        direction TB
        D1[PM: PRD completo + épicos]
        D2[UX: jornadas + design system]
        D3[QA: estratégia de testes]
    end
    subgraph F2["2 · Arquitetura"]
        direction TB
        A1[Arquiteto: visão C4 + ADRs + contratos]
        A2[Security: threat model]
        A3[Data: modelo de dados]
        A4[SRE: ambientes + CI/CD + IaC base]
    end
    subgraph F3["3 · Planejamento"]
        direction TB
        P1[Orq + PM + Arquiteto:<br/>incrementos, caminho crítico]
    end
    subgraph F4["4 · Construção iterativa"]
        direction TB
        C1[Incremento N:<br/>Back + Front + Data]
        C2[Review + QA + Security]
        C3[Deploy staging]
        C1 --> C2 --> C3 --> C1
    end
    subgraph F5["5 · Hardening"]
        direction TB
        H1[QA: regressão total + carga]
        H2[Security: auditoria final]
        H3[SRE: SLOs, alertas, runbooks]
    end
    subgraph F6["6 · Release"]
        direction TB
        R1[SRE: produção com confirmação do usuário]
        R2[Tech Writer: docs + release notes]
    end

    F1 -->|G1| F2 -->|G2| F3 --> F4 -->|G3/G4 por incremento| F5 -->|G4 final| F6 -->|G5| FIM([Entrega ao usuário])
```

Na trilha L, cada incremento é uma **fatia vertical** (UI + API + dados) que passa por G3 e G4 próprios e é demonstrada ao usuário pelo Orquestrador ao fim de cada marco.

### 6.4 🔥 Trilha H: Hotfix / Incidente

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant O as Orquestrador
    participant SRE as SRE
    participant SEC as Security
    participant D as Dev responsável
    participant QA as QA
    participant PM as PM / Tech Writer

    U->>O: "Produção com problema" (ou alerta)
    O->>SRE: Acionamento direto (trilha H)
    SRE->>SRE: Declara incidente + severidade
    SRE->>SRE: MITIGA (rollback / flag / escala)
    opt Suspeita de ataque ou vazamento
        SRE->>SEC: Acionar + preservar evidências
    end
    SRE->>O: Status (mitigado?)
    O->>U: Comunicação do impacto
    O->>D: Fix definitivo
    D->>QA: Correção + teste de regressão
    QA->>SRE: G4 reduzido (regressão focada)
    SRE->>SRE: Deploy + verificação
    SRE->>PM: Postmortem sem culpados
    PM->>O: Ações preventivas no backlog
    O->>U: Resolução + causa raiz + prevenção
```

---

## 7. Gates de qualidade

```mermaid
flowchart LR
    G0{{G0<br/>Intake}} --> G1{{G1<br/>Requisitos}} --> G2{{G2<br/>Design}} --> G3{{G3<br/>Code complete}} --> G4{{G4<br/>Qualidade}} --> G5{{G5<br/>Release}}
    G0 -.- O0[Orquestrador]
    G1 -.- O1[PM aprova<br/>Orq ratifica]
    G2 -.- O2[Arquiteto<br/>+ UX + Security]
    G3 -.- O3[Revisor<br/>não-autor]
    G4 -.- O4[QA<br/>+ Security]
    G5 -.- O5[SRE<br/>+ Tech Writer]
```

| Gate | Aprovador | Evidência mínima |
|---|---|---|
| **G0** Intake | Orquestrador | Trilha, objetivo e restrições no board |
| **G1** Requisitos | PM (Orq ratifica) | PRD com escopo dentro/fora + critérios Gherkin |
| **G2** Design | Arquiteto (+UX, +Security) | ADRs, contrato de API, specs com estados, threat model |
| **G3** Code complete | Revisor designado | PR aprovado por não-autor, CI verde |
| **G4** Qualidade | QA (+Security) | Relatório de QA, zero bug Crítico/Alto, sign-off de segurança |
| **G5** Release | SRE (+Tech Writer) | Pipeline verde, rollback, observabilidade, changelog |

Pular um gate só é possível com registro do Orquestrador em `.squad/decisions.log` (ex.: "trilha S, script local, G5 N/A").

---

## 8. Ciclo de vida de uma tarefa

```mermaid
stateDiagram-v2
    [*] --> BACKLOG
    BACKLOG --> REFINAMENTO: PM detalha
    REFINAMENTO --> PRONTA: DoR atendida
    PRONTA --> EM_ANDAMENTO: executor aceita brief
    EM_ANDAMENTO --> EM_REVISAO: PR aberto + testes verdes
    EM_REVISAO --> EM_ANDAMENTO: review pede mudanças
    EM_REVISAO --> EM_QA: review aprovado (G3)
    EM_QA --> EM_ANDAMENTO: bug encontrado (máx. 3 ciclos)
    EM_QA --> APROVADA: G4 aprovado
    APROVADA --> LIBERADA: deploy (G5)
    LIBERADA --> [*]

    EM_ANDAMENTO --> BLOQUEADA
    EM_REVISAO --> BLOQUEADA
    EM_QA --> BLOQUEADA
    BLOQUEADA --> EM_ANDAMENTO: desbloqueio
```

- **Definition of Ready**: objetivo claro, critérios testáveis, dependências mapeadas, design/contrato disponível, complexidade estimada.
- **Definition of Done**: skill compartilhada [`definition-of-done`](shared/skills/definition-of-done/SKILL.md).

---

## 9. Escalonamento e vetos

### 9.1 Fluxo de escalonamento

```mermaid
flowchart TD
    P([Divergência ou bloqueio]) --> L{Resolvível entre pares<br/>em até 2 rodadas?}
    L -- sim --> OK([Segue o trabalho])
    L -- não --> SUP{Supervisor comum<br/>resolve?}
    SUP -- sim --> REG1[Supervisor decide<br/>e registra] --> OK
    SUP -- "não / cross-domain" --> ORQ{Orquestrador:<br/>decisão interna?}
    ORQ -- sim --> REG2[Orquestrador decide<br/>decisions.log · vinculante] --> OK
    ORQ -- "não: custo, escopo de negócio,<br/>risco legal, credenciais,<br/>ação irreversível,<br/>veto do Security" --> USR[Orquestrador consulta<br/>o usuário com opções<br/>+ recomendação]
    USR --> REG3[Decisão do usuário<br/>registrada] --> OK
```

**Limites anti-loop**

| Situação | Limite | Ao estourar |
|---|---|---|
| Ciclos QA → Dev → QA | 3 | Arquiteto investiga causa raiz; Orquestrador informado |
| Tentativas de corrigir build/teste | 3 | Tarefa BLOQUEADA + escalonamento |
| Rodadas de review de PR | 3 | Arquiteto arbitra |
| Rodadas de esclarecimento de requisito | 2 | PM decide ou Orquestrador pergunta ao usuário |

### 9.2 Poderes de veto

| Quem veta | O quê | Quem derruba |
|---|---|---|
| 🔒 Security | Merge/release com vulnerabilidade Crítica ou Alta | **Somente o usuário** |
| 🧪 QA | Avanço de G4 / release | Orquestrador (registra risco em `risks.md`) |
| 🏛️ Arquiteto | Merge que viola ADR vigente | Orquestrador |
| 🚀 SRE | Deploy sem rollback/observabilidade ou com CI vermelho | Orquestrador (produção com dados de usuários: usuário) |
| 📋 PM | Entrega que não cumpre critério de aceite | Orquestrador |

### 9.3 Ações que sempre exigem o usuário

Primeiro deploy em produção · mudanças destrutivas (drop, exclusão de dados, recriação de banco) · custos recorrentes novos · uso/rotação de credenciais reais · publicação externa (repositório público, pacote, e-mails) · mudança de escopo de negócio ou de stack acordada.

---

## 10. Matriz RACI

**R** = executa · **A** = aprova/responde pelo resultado · **C** = consultado · **I** = informado

| Atividade | Orq | PM | Arq | QA | Sec | UX | TW | BE | FE | Data | SRE |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Intake e classificação de trilha | **A/R** | C | C | I | I | | | | | | |
| Comunicação com o usuário | **A/R** | C | C | | | | | | | | |
| PRD e critérios de aceite | A | **R** | C | C | C | C | | | | | |
| Priorização de backlog | A | **R** | C | | | | | | | | |
| Fluxos e specs de UI | I | A | C | C | | **R** | | | C | | |
| Arquitetura, stack, ADRs | A | C | **R** | C | C | | | C | C | C | C |
| Contrato de API | I | C | **A/R** | C | C | | I | C | C | | |
| Threat model | I | C | C | | **A/R** | | | | | C | C |
| Modelo de dados | I | C | A | | C | | | C | | **R** | |
| Implementação backend | I | | A | C | C | | | **R** | C | C | |
| Implementação frontend | I | | A | C | C | C | | C | **R** | | |
| Migrações de banco | I | | A | | | | | **R** | | **A** (revisão) | C |
| Plano e automação de testes e2e | I | C | C | **A/R** | | | | C | C | | |
| Testes unit/integração | | | A | C | | | | **R** | **R** | **R** | |
| Code review (G3) | I | | **A** | | C | C | | R | R | R | R |
| Aprovação de qualidade (G4) | I | C | I | **A/R** | **A** (seg.) | | | I | I | | |
| CI/CD e IaC | I | | A | C | C | | | C | C | | **R** |
| Deploy e release (G5) | A | I | C | C | C | | C | I | I | I | **R** |
| Documentação e changelog | I | **A** | C | | | | **R** | C | C | | C |
| Resposta a incidente | A | I | C | C | C | | | R | R | R | **R** (lidera) |
| Postmortem | A | C | C | C | C | | **R** | C | C | C | **R** |

---

## 11. Modelos de IA recomendados

### 11.1 Alocação por agente

| Agente | Modelo recomendado | Effort | Alternativa | Por quê |
|---|---|---|---|---|
| Orquestrador | **Claude Opus 5.5** `claude-opus-5-5` | high | Fable 5.2 (trilha L muito complexa) | Roteamento, decomposição e arbitragem têm efeito multiplicador sobre toda a squad |
| Arquiteto de Soluções | **Claude Opus 5.5** | high / xhigh (L) | Fable 5.2 (sistemas críticos) | Decisões caras de reverter, trade-offs, leitura de bases grandes |
| Security Engineer | **Claude Opus 5.5** | high | — | Raciocínio adversarial; achado perdido custa mais que o modelo |
| Product Manager | **Claude Sonnet 5.5** `claude-sonnet-5-5` | high | Opus 5.5 (domínio regulado) | Escrita estruturada de alta qualidade, volume moderado |
| UX/UI Designer | **Claude Sonnet 5.5** | high | Opus 5.5 (design system do zero) | Visão + escrita + mockups HTML/CSS |
| Backend Developer | **Claude Sonnet 5.5** | medium | Opus 5.5 (concorrência, algoritmos) | Maior volume de código, melhor custo-benefício em codificação agentic |
| Frontend Developer | **Claude Sonnet 5.5** | medium | Opus 5.5 (UIs muito interativas) | Volume alto de código + leitura de specs visuais |
| Data Engineer | **Claude Sonnet 5.5** | high | Opus 5.5 (migrações grandes) | Raciocínio cuidadoso sobre schema e planos de execução |
| SRE / DevOps | **Claude Sonnet 5.5** | medium | Opus 5.5 (incidentes complexos) | IaC/pipelines estruturados; em incidente, diagnóstico rápido justifica Opus |
| QA Engineer | **Claude Sonnet 5.5** | medium | Haiku 5.5 (triagem de resultados) | Escrita de testes em volume, análise de falhas |
| Tech Writer | **Claude Haiku 5.5** `claude-haiku-5-5` | medium | Sonnet 5.5 (docs de arquitetura) | Síntese de artefatos existentes, alto volume, baixo risco |

### 11.2 Distribuição por tier

```mermaid
flowchart LR
    subgraph T1["Tier Premium · Opus 5.5 · US$ 4 / 20 por MTok"]
        O[Orquestrador]
        A[Arquiteto]
        S[Security]
    end
    subgraph T2["Tier Balanceado · Sonnet 5.5 · US$ 2 / 10 por MTok"]
        PM[PM]
        UX[UX/UI]
        BE[Backend]
        FE[Frontend]
        DE[Data]
        SRE[SRE]
        QA[QA]
    end
    subgraph T3["Tier Rápido · Haiku 5.5 · US$ 0,10 / 0,50 por MTok"]
        TW[Tech Writer]
    end
```

> Preços de referência da API da Anthropic (entrada/saída por milhão de tokens) segundo a documentação vigente em nov/2026. Confirme na página oficial de preços antes de orçar.

**Lógica da distribuição:** o modelo mais forte vai para onde o erro é mais caro e o volume é menor (decidir, projetar, auditar). O modelo balanceado vai para onde o volume é alto (codar, testar, especificar). O modelo rápido fica com o trabalho de síntese.

**Dicas de operação:**
- O Opus 5.5 usa effort `medium` por padrão. Para Orquestrador, Arquiteto e Security, configure `high` explicitamente.
- O Arquiteto pode **promover** uma tarefa específica de Sonnet para Opus (ex.: um algoritmo de concorrência) indicando isso no task brief.
- Para um orçamento menor, o Orquestrador pode rodar em Sonnet 5.5 se a maior parte da demanda for trilha S. Mantenha Arquiteto e Security em Opus.
- Para uma qualidade máxima em projetos de longo horizonte, use Claude Fable 5.2 (`claude-fable-5-2`) no Orquestrador e no Arquiteto. O custo é cerca de 2x o do Opus 5.5.
- **Se o openbot usar outro provedor:** mantenha a lógica por tier (premium / balanceado / rápido) e mapeie para os modelos equivalentes do provedor.

---

## 12. Mapa de skills

### 12.1 Skills compartilhadas ([`shared/skills/`](shared/skills))

| Skill | Descrição | Atribuída a |
|---|---|---|
| [`handoff-protocol`](shared/skills/handoff-protocol/SKILL.md) | Delegar, aceitar e entregar tarefas com contrato formal | **Todos** |
| [`escalation`](shared/skills/escalation/SKILL.md) | Escalonar bloqueios e conflitos com opções + recomendação | Todos, exceto Tech Writer |
| [`git-workflow`](shared/skills/git-workflow/SKILL.md) | Branch, commit, PR, revisão obrigatória | Arquiteto, Backend, Frontend, Data, SRE |
| [`definition-of-done`](shared/skills/definition-of-done/SKILL.md) | Checklist universal de conclusão | Orquestrador, QA, Backend, Frontend |

### 12.2 Skills próprias por agente

| Agente | Skills |
|---|---|
| Orquestrador | `workflow-routing` · `task-decomposition` · `quality-gates` · `status-reporting` |
| Product Manager | `prd-writing` · `acceptance-criteria` · `backlog-prioritization` |
| Arquiteto | `system-design` · `adr-writing` · `api-contract-design` · `tech-stack-selection` |
| QA | `test-planning` · `test-automation` · `bug-reporting` · `regression-gate` |
| Security | `threat-modeling` · `secure-code-review` · `dependency-audit` · `secrets-management` |
| UX/UI | `user-flow-mapping` · `design-system` · `wireframe-spec` · `accessibility-wcag` |
| Tech Writer | `technical-docs` · `api-docs` · `changelog-release-notes` |
| Backend | `api-implementation` · `database-migrations` · `backend-testing` |
| Frontend | `component-development` · `state-and-data-fetching` · `frontend-testing` · `web-performance` |
| Data Engineer | `data-modeling` · `query-optimization` · `data-pipelines` |
| SRE / DevOps | `ci-cd-pipeline` · `infrastructure-as-code` · `observability` · `deploy-release` · `incident-response` |

**Total:** 4 skills compartilhadas + 41 skills próprias.

---

## 13. Estrutura de diretórios

```
orbits/
├── SQUAD.md                         ← este documento
├── shared/
│   ├── PROTOCOLO.md                 ← regras operacionais (carregar em todos os agentes)
│   ├── templates/
│   │   ├── task-brief.md            ← delegação
│   │   ├── entrega.md               ← retorno de tarefa
│   │   ├── prd.md
│   │   ├── adr.md
│   │   └── bug-report.md
│   └── skills/
│       ├── handoff-protocol/SKILL.md
│       ├── escalation/SKILL.md
│       ├── git-workflow/SKILL.md
│       └── definition-of-done/SKILL.md
└── agents/
    ├── 00-orquestrador/          (prompt.md · AGENTS.md · config.yaml · skills/×4)
    ├── 01-product-manager/       (… · skills/×3)
    ├── 02-arquiteto-solucoes/    (… · skills/×4)
    ├── 03-qa-engineer/           (… · skills/×4)
    ├── 04-security-engineer/     (… · skills/×4)
    ├── 10-ux-ui-designer/        (… · skills/×4)
    ├── 11-tech-writer/           (… · skills/×3)
    ├── 20-backend-developer/     (… · skills/×3)
    ├── 21-frontend-developer/    (… · skills/×4)
    ├── 22-data-engineer/         (… · skills/×3)
    └── 23-sre-devops/            (… · skills/×5)
```

A numeração dos diretórios espelha a hierarquia: `0x` = Orquestrador e reportes diretos, `1x` = ramo do PM, `2x` = ramo do Arquiteto.

---

## 14. Como implantar no openbot

1. **Crie os agentes na ordem da hierarquia**: Orquestrador → PM, Arquiteto, QA, Security → demais. Assim as referências de supervisão já existem quando cada agente é criado.
2. **Para cada agente:**
   - **Instruções/system prompt:** o texto de `prompt.md` abaixo da linha `---`. Cada um tem entre 1.370 e 1.670 caracteres, dentro do limite de 2.000 do openbot. O fluxo detalhado e os princípios ficam na seção "Modo de trabalho detalhado" do `AGENTS.md`.
   - **Arquivo de regras / contexto fixo:** `AGENTS.md` do agente + `shared/PROTOCOLO.md`.
   - **Modelo e effort:** conforme `config.yaml` (`modelo.recomendado`, `modelo.effort`).
   - **Skills:** suba as pastas de `skills/` do agente e as compartilhadas listadas em `config.yaml > skills.compartilhadas`. O formato `SKILL.md` com frontmatter `name`/`description` é o padrão aberto de Agent Skills. Se o openbot usar outro formato, o conteúdo pode ir como "conhecimento" ou "instruções adicionais".
   - **Permissões de ferramentas:** aplique `ferramentas.permitidas` / `proibidas` no que a plataforma suportar (escopo de diretórios, shell, git, deploy).
3. **Configure o roteamento:** só o Orquestrador recebe mensagens do usuário. Os demais recebem mensagens apenas dos agentes listados em `reporta_a`, `supervisiona` e `canais_laterais`.
4. **Workspace compartilhado:** todos os agentes acessam o mesmo repositório. Crie `.squad/board.md`, `.squad/decisions.log`, `.squad/risks.md` e `.squad/handoffs/` no primeiro projeto.
5. **Credenciais:** insira-as você mesmo no cofre/ambiente da plataforma. Os agentes referenciam por nome e nunca recebem valores em mensagens.
6. **Calibre com um piloto:** rode uma demanda trilha S e uma trilha M. Observe onde houve loops, perguntas desnecessárias ou gates pulados, e ajuste os `AGENTS.md`.

---

## 15. Exemplo ponta a ponta

**Pedido:** *"Quero um sistema de agendamento para minha clínica, com área do paciente e painel para recepção."*

| Passo | Agente | Ação | Artefato |
|---|---|---|---|
| 1 | Orquestrador | Classifica como **trilha L** (produto novo + dados de saúde = dado pessoal sensível). Pergunta ao usuário: nº de profissionais, hospedagem preferida, integração com WhatsApp/e-mail? | `.squad/board.md` |
| 2 | PM | PRD com épicos: Agenda, Área do paciente, Painel da recepção, Notificações. Critérios em Gherkin, RNF de LGPD | `docs/product/EPIC-1..4.md` |
| 3 | UX/UI | Jornadas paciente/recepção, design system, specs de 9 telas | `docs/design/` |
| 4 | QA | Estratégia de testes + matriz de rastreabilidade | `docs/qa/plano-*.md` |
| 5 | Arquiteto | Monólito modular (Next.js + PostgreSQL), ADRs, OpenAPI | `docs/architecture/`, `docs/adr/`, `docs/api/` |
| 6 | Security | Threat model: dados de saúde, IDOR em agendamentos, rate limit no login | `docs/security/threat-model-*.md` |
| 7 | Data | Modelo ER (paciente, profissional, agenda, consulta), classificação LGPD, índices | `docs/data/modelo.md` |
| 8 | SRE | Repositório, CI, docker compose local, staging | `infra/`, `.github/workflows/` |
| 9 | Orq + PM + Arq | 4 incrementos verticais; caminho crítico = Agenda | `.squad/board.md` |
| 10 | Backend / Frontend | Incremento 1 em paralelo via contrato + mocks | `src/`, PRs |
| 11 | QA / Security | G4 + secure review por incremento; bugs voltam aos devs | `docs/qa/`, `docs/security/` |
| 12 | Orquestrador | Demonstra cada incremento ao usuário e coleta feedback | Relatório de status |
| 13 | QA / Security / SRE | Hardening: regressão total, carga, auditoria, SLOs e alertas | Relatórios, runbooks |
| 14 | Orquestrador → Usuário | Pede confirmação do primeiro deploy em produção e do custo mensal estimado | Pedido de decisão |
| 15 | SRE / Tech Writer | Release em produção + README, guia da recepção, release notes | `docs/user/`, `CHANGELOG.md` |
| 16 | Orquestrador | Entrega final com evidências, limitações e próximos passos | Relatório de entrega |
