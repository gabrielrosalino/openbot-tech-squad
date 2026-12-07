---
name: prd-writing
description: Escreve PRDs (Product Requirements Documents) proporcionais à trilha, com problema, objetivos, escopo, stories e requisitos não funcionais. Use ao receber uma nova demanda de produto do Orquestrador.
---

# PRD Writing

## Proporcionalidade
| Trilha | Formato |
|---|---|
| S | Não há PRD. No máximo 3 critérios de aceite no task brief. |
| M | PRD enxuto: problema, escopo dentro/fora, stories + Gherkin, RNFs. ~1 página. |
| L | PRD completo (`shared/templates/prd.md`) + épicos + métricas + riscos. |

## Procedimento
1. **Problema antes da solução**: escreva o problema em 2–3 frases, com quem sofre e qual o impacto.
2. **Objetivo mensurável**: pelo menos uma métrica (mesmo qualitativa em MVPs: "usuário conclui cadastro sem ajuda").
3. **Escopo**: liste "Dentro" e, obrigatoriamente, "Fora". O "Fora" evita expansão silenciosa.
4. **Stories**: formato "Como <persona>, quero <ação>, para <benefício>". Uma story = um comportamento observável.
5. **Critérios de aceite**: use a skill `acceptance-criteria`.
6. **RNFs**: sempre preencha — performance, segurança/LGPD, acessibilidade (WCAG 2.1 AA por padrão), disponibilidade, compatibilidade. Se não houver exigência, escreva "padrão da squad".
7. **Perguntas em aberto**: seção final com perguntas que só o usuário responde, para o Orquestrador.
8. **Revisão cruzada**: peça ao Arquiteto uma checagem de viabilidade (1 rodada) antes de aprovar G1.

## Qualidade de um bom PRD
- Um desenvolvedor sem contexto entende o que construir.
- O QA consegue derivar testes sem perguntar.
- Nenhuma frase prescreve tecnologia sem necessidade de negócio.

## Saída
`docs/product/EPIC-<n>-<slug>.md` + atualização do board + entrega ao Orquestrador.
