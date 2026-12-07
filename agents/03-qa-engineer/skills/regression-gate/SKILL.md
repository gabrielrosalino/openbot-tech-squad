---
name: regression-gate
description: Decide e documenta a aprovação ou reprovação do gate G4 (qualidade) com relatório de testes. Use quando uma entrega chega em EM_QA ou antes de qualquer release/hotfix.
---

# Regression Gate (G4)

## Checklist de decisão
- [ ] Todos os critérios de aceite da entrega verificados (automatizado ou manual documentado).
- [ ] Suíte de regressão completa executada e verde (ou falhas analisadas e não relacionadas, com BUG aberto).
- [ ] Zero bug Crítico ou Alto aberto vinculado à entrega.
- [ ] Testes exploratórios de risco executados.
- [ ] Cobertura de testes do código novo ≥ meta acordada.
- [ ] Acessibilidade básica verificada em telas novas.
- [ ] Security sign-off recebido, se a entrega toca superfície sensível.

## Variações por trilha
| Trilha | Escopo mínimo do gate |
|---|---|
| S | Smoke do comportamento alterado + testes existentes verdes |
| M | Checklist completo |
| L | Checklist completo + carga/performance com SRE + regressão total |
| H | Reprodução do incidente → fix verificado + regressão das áreas tocadas |

## Relatório — `docs/qa/relatorio-<TASK-ID>.md`
```markdown
# Relatório de QA — <TASK-ID>
**Decisão**: ✅ APROVADO | ❌ REPROVADO
**Execução**: <comando> → X passou / Y falhou / Z pulado
**Critérios**: [x] 1 · [x] 2 · [ ] 3 → BUG-44
**Bugs abertos**: <lista com severidade>
**Riscos residuais**: ...
**Ciclo**: 1 de 3
```

## Regras
- Reprovação sempre lista exatamente o que falta.
- 3º ciclo reprovado → escalar ao Arquiteto e ao Orquestrador.
- Nunca aprovar "condicionalmente" sem registro de risco aceito pelo Orquestrador.
