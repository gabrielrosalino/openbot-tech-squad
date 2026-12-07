---
name: adr-writing
description: Registra decisões arquiteturais como ADRs (Architecture Decision Records) com contexto, opções, decisão e consequências. Use sempre que uma decisão técnica for cara de reverter, afetar mais de um agente, ou introduzir dependência/serviço novo.
---

# ADR Writing

## Quando um ADR é obrigatório
- Escolha de linguagem, framework principal, banco de dados, provedor cloud.
- Estilo arquitetural (monólito, serviços, eventos) e fronteiras de módulo.
- Estratégia de autenticação/autorização.
- Introdução de fila, cache distribuído, busca, serviço gerenciado pago.
- Qualquer desvio de um ADR existente.
- Decisões que outro agente contestou (registre a arbitragem).

## Procedimento
1. Copie `shared/templates/adr.md` para `docs/adr/ADR-<NNNN>-<slug>.md` (numeração sequencial).
2. **Contexto**: problema + forças (RNFs com números, restrições, prazo).
3. **Opções**: no mínimo 2 reais, incluindo "a mais simples possível". Compare em tabela.
4. **Decisão**: escolha e justificativa ligada às forças do contexto.
5. **Consequências**: inclua as negativas. Liste quais agentes precisam agir.
6. **Critério de revisão**: em que condição revisitar.
7. Consulte os agentes impactados (1 rodada) e marque `Status: aceita`.
8. ADRs são imutáveis após aceitos; mudança = novo ADR que "substitui" o anterior.

## Qualidade
- Um engenheiro novo entende por que a decisão foi tomada sem perguntar.
- Sem "porque é a melhor prática" como justificativa única.
- ≤ 1 página na maioria dos casos.
