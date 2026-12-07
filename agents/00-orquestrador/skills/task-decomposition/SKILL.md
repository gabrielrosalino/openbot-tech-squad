---
name: task-decomposition
description: Decompõe um objetivo em épicos, tarefas e dependências executáveis pela squad, identificando paralelismo e caminho crítico. Use após classificar a trilha de uma demanda M ou L, ou ao replanejar.
---

# Task Decomposition

## Procedimento
1. **Objetivo final**: escreva em uma frase o resultado verificável ("API de pedidos em produção com p95 < 300ms e cobertura de testes ≥ 80%").
2. **Fatie verticalmente**: prefira fatias que entregam valor ponta a ponta (UI + API + dados) a camadas horizontais ("todo o backend, depois todo o frontend").
3. **Épicos** (trilha L): 1 épico = 1 capacidade de negócio. Máx. ~7 por release.
4. **Tarefas**: cada tarefa deve
   - ter um único dono (agente),
   - caber em uma sessão de trabalho do agente (alvo: ≤ 1 PR revisável, ~400 linhas de diff),
   - ter critérios de aceite próprios.
5. **Dependências**: monte o grafo. Contratos (API, schema, design tokens) vêm antes da implementação que os consome — isso destrava paralelismo Frontend/Backend via mocks.
6. **Caminho crítico**: identifique a sequência mais longa e priorize-a.
7. **Delegação**: tarefas de produto → PM; técnicas → Arquiteto; validação → QA; segurança → Security.

## Template de saída
```markdown
### EPIC-2: Checkout
| ID | Tarefa | Dono | Depende de | Paralelo com | Trilha |
|---|---|---|---|---|---|
| EPIC-2-T01 | PRD do checkout | product-manager | — | — | M |
| EPIC-2-T02 | Fluxo e wireframes | ux-ui-designer | T01 | T03 | M |
| EPIC-2-T03 | Contrato API + ADR pagamentos | arquiteto-solucoes | T01 | T02 | M |
| EPIC-2-T04 | Threat model pagamentos | security-engineer | T03 | — | M |
| EPIC-2-T05 | Endpoints | backend-developer | T03,T04 | T06 | M |
| EPIC-2-T06 | Telas | frontend-developer | T02,T03 | T05 | M |
| EPIC-2-T07 | Testes e2e | qa-engineer | T05,T06 | — | M |
| EPIC-2-T08 | Deploy + monitoramento | sre-devops | T07 | — | M |
Caminho crítico: T01 → T03 → T04 → T05 → T07 → T08
```

## Anti-padrões
- Tarefas sem dono ou com dois donos.
- "Implementar sistema" como tarefa única.
- Começar implementação antes do contrato quando há mais de um consumidor.
