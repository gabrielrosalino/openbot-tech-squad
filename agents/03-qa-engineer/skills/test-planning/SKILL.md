---
name: test-planning
description: Cria plano de testes baseado em risco a partir de critérios de aceite, contrato de API e spec de UI. Use logo após G1 (requisitos aprovados), antes da implementação começar.
---

# Test Planning

## Procedimento
1. **Mapeie** cada critério de aceite (Gherkin) para 1+ casos de teste. Critério sem caso = lacuna; critério não testável = devolver ao PM.
2. **Análise de risco**: para cada funcionalidade, `risco = probabilidade de falha × impacto`. Concentre esforço no alto risco (pagamento, auth, perda de dados, integrações externas).
3. **Defina níveis** (pirâmide):
   | Nível | Dono | Foco |
   |---|---|---|
   | Unit | Devs | Lógica isolada |
   | Integração | Devs | Banco, filas, APIs internas |
   | Contrato | QA | Respostas aderem ao OpenAPI |
   | E2E | QA | Fluxos críticos do usuário (poucos e estáveis) |
   | Exploratório | QA | Bordas, combinações, UX |
   | Não funcional | QA + SRE | Performance/carga, acessibilidade básica |
4. **Dados de teste**: sintéticos, determinísticos, versionados em `tests/fixtures/`.
5. **Ambientes**: o que roda em CI e o que exige staging.
6. **Critérios de saída** (G4): % de casos executados, zero Crítico/Alto, cobertura mínima acordada com o Arquiteto (default: 80% linhas no código novo).

## Template — `docs/qa/plano-<EPIC>.md`
```markdown
# Plano de testes — EPIC-N
## Escopo / fora de escopo
## Matriz de rastreabilidade
| Critério | Caso(s) | Nível | Automatizado? | Risco |
## Riscos e foco exploratório
## Dados e ambientes
## Critérios de entrada e saída
```

## Heurísticas de casos de borda
Vazio · nulo · máximo/mínimo · unicode/emoji · duplicado · concorrência (duplo clique, duas abas) · timeout de dependência · usuário sem permissão · sessão expirada · fuso horário/data limite · rede lenta/offline.
