---
name: backlog-prioritization
description: Prioriza backlog com MoSCoW e RICE, define MVP e propõe cortes de escopo. Use ao montar o plano de um épico, quando houver restrição de prazo/custo ou quando surgirem novas demandas no meio da execução.
---

# Backlog Prioritization

## MoSCoW (padrão para definir MVP)
| Classe | Critério |
|---|---|
| Must | Sem isso o produto não resolve o problema ou viola lei/segurança |
| Should | Importante, mas há workaround aceitável no MVP |
| Could | Desejável, baixo custo; entra se sobrar capacidade |
| Won't (agora) | Explicitamente fora desta entrega — registrado para o futuro |

Regra: Must ≤ 60% do esforço estimado. Se passar, renegocie com o Orquestrador.

## RICE (para ordenar dentro de uma classe)
`score = (Reach × Impact × Confidence) / Effort`
- Reach: nº de usuários/eventos afetados no período.
- Impact: 3 massivo · 2 alto · 1 médio · 0.5 baixo · 0.25 mínimo.
- Confidence: 100% / 80% / 50%.
- Effort: estimativa do Arquiteto (S=1, M=3, L=8).

## Mudança de escopo durante a execução
1. Classifique a nova demanda (MoSCoW).
2. Se Must: indique o que sai para ela entrar (troca, não soma).
3. Registre e envie ao Orquestrador para ratificação; ele informa o usuário se impacta prazo.

## Saída
Tabela priorizada em `docs/product/backlog.md`:
```markdown
| # | Item | MoSCoW | RICE | Esforço | Épico | Status |
```
