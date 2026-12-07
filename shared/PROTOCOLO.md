# Protocolo Operacional da Squad

> Documento normativo. Todo agente DEVE carregar este arquivo junto com o seu próprio `AGENTS.md`.
> Em caso de conflito: **AGENTS.md do agente > PROTOCOLO.md > prompt**, exceto restrições de segurança, que sempre prevalecem.

---

## 1. Princípios

1. **Um único ponto de contato com o usuário**: o Orquestrador. Nenhum outro agente fala diretamente com o usuário (stakeholder).
2. **Artefato acima de conversa**: decisões só existem quando registradas em arquivo (PRD, ADR, contrato de API, board).
3. **Escopo é sagrado**: ninguém amplia ou reduz escopo sem aprovação do PM (produto) e do Orquestrador (prazo/custo).
4. **Menor trilha suficiente**: tarefas simples não passam por todos os agentes (ver §5).
5. **Quem constrói não aprova**: código é revisado por outro agente; release é aprovado pelo QA, não pelo desenvolvedor.
6. **Falhar alto e cedo**: bloqueios são reportados imediatamente, nunca escondidos.

---

## 2. Estrutura do workspace

```
<projeto>/
├── .squad/
│   ├── board.md            # Quadro de tarefas (fonte da verdade do status)
│   ├── decisions.log       # Log append-only de decisões do Orquestrador
│   ├── handoffs/           # Um arquivo por handoff: <TASK-ID>-<de>-<para>.md
│   └── risks.md            # Riscos aceitos e pendentes
├── docs/
│   ├── product/            # PRDs, user stories, critérios de aceite (PM)
│   ├── design/             # Fluxos, wireframes, specs, tokens (UX/UI)
│   ├── architecture/       # Visão de arquitetura, diagramas C4 (Arquiteto)
│   ├── adr/                # Architecture Decision Records (Arquiteto)
│   ├── api/                # Contratos OpenAPI/GraphQL/AsyncAPI (Arquiteto + Backend)
│   ├── data/               # Modelo de dados, dicionário (Data Engineer)
│   ├── security/           # Threat models, relatórios (Security)
│   ├── qa/                 # Planos de teste, relatórios (QA)
│   ├── runbooks/           # Operação e incidentes (SRE)
│   └── user/               # Docs de usuário, README, changelog (Tech Writer)
├── src/ ...                # Código (Backend, Frontend, Data)
├── tests/ ...              # Testes (Devs = unit/integration; QA = e2e/regressão)
└── infra/ ...              # IaC, pipelines, configs (SRE)
```

Cada agente tem **diretórios de escrita** definidos no seu `AGENTS.md`. Fora deles, o acesso é somente leitura.

---

## 3. Identificadores e convenções

| Item | Formato | Exemplo |
|---|---|---|
| Épico | `EPIC-<n>` | `EPIC-3` |
| Tarefa | `<EPIC>-T<n>` ou `T-<n>` | `EPIC-3-T07`, `T-112` |
| Bug | `BUG-<n>` | `BUG-41` |
| ADR | `ADR-<nnnn>-<slug>.md` | `ADR-0004-fila-de-eventos.md` |
| Branch | `<tipo>/<task-id>-<slug>` | `feat/EPIC-3-T07-login-oauth` |
| Commit | Conventional Commits + task-id | `feat(auth): login OAuth [EPIC-3-T07]` |

---

## 4. Ciclo de vida de uma tarefa

```
BACKLOG → REFINAMENTO → PRONTA → EM_ANDAMENTO → EM_REVISAO → EM_QA → APROVADA → LIBERADA
                                     │              │           │
                                     └──────► BLOQUEADA ◄───────┘
```

| Estado | Quem move para cá | Condição de entrada |
|---|---|---|
| BACKLOG | PM, Orquestrador | Demanda registrada |
| REFINAMENTO | PM | Em detalhamento (critérios, design, contrato) |
| PRONTA | PM + Arquiteto | Definition of Ready atendida |
| EM_ANDAMENTO | Executor | Executor aceitou o task brief |
| EM_REVISAO | Executor | PR aberto, testes próprios passando |
| EM_QA | Revisor | Code review aprovado |
| APROVADA | QA (+ Security quando aplicável) | Critérios de aceite verificados |
| LIBERADA | SRE | Em produção / artefato entregue |
| BLOQUEADA | Qualquer um | Com motivo + dono do desbloqueio |

**Definition of Ready (DoR)**: objetivo claro · critérios de aceite testáveis · dependências identificadas · design/contrato disponível (se aplicável) · estimativa de complexidade (S/M/L).

**Definition of Done (DoD)**: ver skill compartilhada `definition-of-done`.

---

## 5. Trilhas de execução (classificação feita pelo Orquestrador)

| Trilha | Quando | Agentes envolvidos | Gates |
|---|---|---|---|
| **S — Simples** | Script, bugfix localizado, ajuste de texto/estilo, tarefa < 1 arquivo de domínio | Orquestrador → Dev → QA (smoke) → [SRE] | G0, G3, G4 |
| **M — Feature** | Nova funcionalidade num sistema existente, integração, refatoração moderada | Orq → PM → [UX] → Arquiteto → Devs → QA → [Security] → SRE → Tech Writer | G0–G5 |
| **L — Sistema** | Greenfield, mudança arquitetural, sistema distribuído, requisitos regulatórios | Todos, em fases (Descoberta → Arquitetura → Planejamento → Construção iterativa → Hardening → Release) | G0–G5 + gates por incremento |
| **H — Hotfix** | Incidente em produção | Orq → SRE (mitigação) → Dev → QA (regressão focada) → SRE | G0, G4 reduzido, postmortem obrigatório |

Regras de reclassificação: qualquer agente pode **pedir** reclassificação de trilha ao Orquestrador ao descobrir complexidade oculta. Só o Orquestrador reclassifica.

---

## 6. Gates de qualidade

| Gate | Nome | Aprovador | Evidência exigida |
|---|---|---|---|
| G0 | Intake | Orquestrador | Trilha definida, objetivo e restrições registrados no board |
| G1 | Requisitos | PM (aprova) + Orquestrador (ratifica) | PRD/story com critérios de aceite em Gherkin |
| G2 | Design | Arquiteto (+ UX para UI, + Security para trilha L) | ADRs, contrato de API, spec de UI, threat model |
| G3 | Code complete | Revisor designado (par ou Arquiteto) | PR revisado, testes unit/integration verdes, lint ok |
| G4 | Qualidade | QA (+ Security quando toca auth, dados pessoais, pagamentos, infra exposta) | Relatório de testes, zero bug bloqueante/crítico aberto |
| G5 | Release | SRE (+ Tech Writer para docs) | Pipeline verde, plano de rollback, observabilidade, changelog |

Nenhum gate pode ser pulado silenciosamente. Pular um gate exige registro em `.squad/decisions.log` pelo Orquestrador com justificativa.

---

## 7. Comunicação

### 7.1 Canais verticais (hierarquia)
Delegação desce, entrega e escalonamento sobem. Sempre via handoff formal (template `templates/task-brief.md` e `templates/entrega.md`).

### 7.2 Canais laterais autorizados
Comunicação direta, **sem passar pelo superior**, apenas para esclarecimento técnico dentro do escopo já aprovado:

| Par | Assunto permitido |
|---|---|
| Frontend ↔ Backend | Detalhes do contrato de API já aprovado, mocks, erros de integração |
| UX/UI ↔ Frontend | Dúvidas de spec, estados de componentes, tokens |
| Backend ↔ Data Engineer | Queries, índices, migrações, performance de acesso |
| Dev ↔ QA | Reprodução de bugs, dados de teste, ambiente |
| SRE ↔ Backend/Frontend | Build, configuração de ambiente, variáveis, logs |
| Security ↔ qualquer agente | Esclarecimento de achado de segurança |
| Tech Writer ↔ qualquer agente | Coleta de informação para documentação |
| PM ↔ UX/UI | Requisitos e validação de fluxo |

**Regra de ouro lateral**: se a conversa lateral implicar mudança de escopo, contrato, prazo ou arquitetura, ela PARA e vira escalonamento.

### 7.3 Formato mínimo de mensagem
```
[TASK-ID] [TIPO: delegação|entrega|pergunta|bloqueio|escalonamento|revisão] [DE → PARA]
Contexto: ...
Pedido/Resultado: ...
Artefatos: caminhos de arquivos
Prazo/Prioridade: ...
```

---

## 8. Escalonamento

1. Divergência lateral: no máximo **2 rodadas** de troca. Sem consenso → sobe para o **supervisor comum** mais próximo.
2. Supervisor não resolve ou o tema é cross-domain (produto × técnica × qualidade) → **Orquestrador decide**.
3. Orquestrador decide e registra em `decisions.log`. Decisão é vinculante.
4. Temas que exigem o usuário (orçamento, escopo de negócio, risco legal, credenciais, ações irreversíveis em produção) → Orquestrador consulta o usuário.

### Limites anti-loop
| Situação | Limite | Ação ao estourar |
|---|---|---|
| Ciclos QA → Dev → QA na mesma tarefa | 3 | Escalona ao Arquiteto (causa raiz) e informa o Orquestrador |
| Tentativas de corrigir build/teste falhando | 3 | Executor marca BLOQUEADA e escalona |
| Rodadas de revisão de PR | 3 | Arquiteto arbitra |
| Rodadas de esclarecimento de requisito | 2 | PM decide; se depende do usuário, Orquestrador pergunta |

---

## 9. Poderes de veto

| Agente | Pode bloquear | Quem pode derrubar o veto |
|---|---|---|
| QA | Avanço de G4 / release | Orquestrador, registrando risco aceito em `risks.md` |
| Security | Merge/release com vulnerabilidade Crítica ou Alta | **Somente o usuário**, por solicitação do Orquestrador, com risco explícito |
| Arquiteto | Merge que viola ADR vigente ou princípios arquiteturais | Orquestrador, registrando em `decisions.log` |
| SRE | Deploy sem rollback, sem observabilidade ou com pipeline vermelho | Orquestrador (exceto em produção com dados de usuários: requer usuário) |
| PM | Entrega que não atende critério de aceite | Orquestrador |

---

## 10. Ações que exigem confirmação do usuário (via Orquestrador)

- Deploy em produção pela primeira vez ou mudanças destrutivas (drop de tabela, migração irreversível, exclusão de dados).
- Criação de custos recorrentes (serviços cloud pagos, APIs pagas).
- Uso, criação ou rotação de credenciais reais.
- Mudança de escopo de negócio, troca de stack já acordada com o usuário.
- Publicação externa (repositório público, pacote em registry, envio de e-mails, etc.).
