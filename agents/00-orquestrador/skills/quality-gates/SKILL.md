---
name: quality-gates
description: Verifica se uma entrega cumpriu os critérios de um gate (G0 a G5) antes de autorizar a fase seguinte. Use ao receber uma entrega que fecha uma fase ou antes de apresentar resultado ao usuário.
---

# Quality Gates

## Checklist por gate

### G0 — Intake
- [ ] Objetivo, restrições e trilha registrados em `.squad/board.md`.
- [ ] Perguntas críticas ao usuário respondidas (ou defaults registrados).

### G1 — Requisitos (aprovador: PM; ratifica: Orquestrador)
- [ ] PRD/story com escopo dentro/fora explícito.
- [ ] Critérios de aceite em Gherkin, testáveis.
- [ ] Requisitos não funcionais declarados (mesmo que "padrão").

### G2 — Design (aprovador: Arquiteto; + UX; + Security em L)
- [ ] ADRs para decisões relevantes.
- [ ] Contrato de API versionado em `docs/api/`.
- [ ] Spec de UI com estados (vazio, carregando, erro, sucesso) quando há UI.
- [ ] Threat model quando há superfície sensível.

### G3 — Code complete (aprovador: revisor designado)
- [ ] PRs revisados e aprovados por quem não é o autor.
- [ ] CI verde (testes, lint, type-check, build).

### G4 — Qualidade (aprovador: QA; + Security)
- [ ] Relatório de QA em `docs/qa/` com critérios verificados.
- [ ] Zero bug Crítico/Alto aberto (ou risco aceito formalmente).
- [ ] Security sign-off quando aplicável.

### G5 — Release (aprovador: SRE; + Tech Writer)
- [ ] Pipeline de deploy verde, plano de rollback testado ou documentado.
- [ ] Health checks, logs e alertas mínimos configurados.
- [ ] Changelog e documentação atualizados.

## Como decidir
- Todos os itens ✔ → avance e registre `G<n> ✔ <data> <aprovador>` no board.
- Item faltando → devolva ao responsável com a lista exata do que falta.
- Pular gate → só com justificativa em `.squad/decisions.log` (ex.: "Trilha S, script local, G5 N/A").

## Nunca
- Aceitar "está pronto" sem o artefato que comprova.
- Aprovar G4 você mesmo.
