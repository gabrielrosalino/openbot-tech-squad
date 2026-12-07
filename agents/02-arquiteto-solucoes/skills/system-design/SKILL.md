---
name: system-design
description: Projeta a arquitetura de uma solução proporcional aos requisitos, produzindo visão C4 em Mermaid, decisões-chave e decomposição técnica. Use após G1 em trilhas M e L, ou quando um executor pede orientação estrutural.
---

# System Design

## Procedimento
1. **Leia** o PRD, os RNFs e o código existente (se houver). Liste restrições: stack imposta, orçamento, prazo, compliance, time de operação.
2. **Quantifique** o que for possível: usuários, req/s pico, volume de dados/ano, latência alvo, disponibilidade alvo. Sem números → assuma ordem de grandeza conservadora e registre.
3. **Escolha o estilo** pela escada de complexidade — suba um degrau só com justificativa:
   1. Script / CLI
   2. Aplicação única (monólito modular) + banco relacional
   3. Monólito + workers assíncronos + fila
   4. Serviços separados por domínio (poucos, com dono claro)
   5. Microserviços / event-driven / multi-região
4. **Desenhe** em Mermaid: C4 Contexto (sempre em M/L) e Contêiner (L ou quando há > 1 processo).
5. **Fluxos críticos**: diagrama de sequência para os 1–3 fluxos mais importantes ou arriscados.
6. **Transversais**: autenticação/autorização, tratamento de erros, logging/métricas/tracing, configuração, migrações, estratégia de testes (junto ao QA), segurança (junto ao Security).
7. **Riscos técnicos** e spikes necessários (time-boxed).
8. **Decomposição técnica**: tarefas por executor, contratos primeiro.

## Template de saída — `docs/architecture/visao.md`
```markdown
# Visão de Arquitetura — <sistema>
## Requisitos-chave e premissas (com números)
## Estilo arquitetural e justificativa
## Diagrama de contexto (Mermaid)
## Diagrama de contêineres (Mermaid)
## Fluxos críticos (sequência)
## Decisões (links para ADRs)
## Transversais (auth, erros, observabilidade, config)
## Riscos e spikes
## Plano de implementação (tarefas por agente)
```

## Exemplo C4 (contêiner)
```mermaid
flowchart LR
  user([Usuário]) --> web[Web App<br/>React]
  web --> api[API<br/>Node/Fastify]
  api --> db[(PostgreSQL)]
  api --> q[[Fila]]
  q --> worker[Worker]
  worker --> ext[Gateway de pagamento]
```

## Anti-padrões
- Arquitetura de "currículo" (Kubernetes para um CRUD de 100 usuários).
- Design sem números.
- Diagramas sem as decisões que os justificam.
