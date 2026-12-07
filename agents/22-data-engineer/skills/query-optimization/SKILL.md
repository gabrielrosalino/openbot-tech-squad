---
name: query-optimization
description: Diagnostica e otimiza queries lentas com base em planos de execução e métricas, propondo índices, reescritas ou mudanças de acesso. Use quando houver endpoint lento, alerta de banco ou revisão de queries de uma feature nova.
---

# Query Optimization

## Procedimento
1. **Meça**: obtenha a query real (log de queries lentas, `pg_stat_statements`, APM) e sua frequência.
2. **Plano**: `EXPLAIN (ANALYZE, BUFFERS)` em ambiente com volume representativo (nunca otimize contra tabela vazia).
3. **Diagnostique** sinais:
   - Seq Scan em tabela grande com filtro seletivo → índice ausente.
   - Estimativa de linhas muito diferente do real → estatísticas (`ANALYZE`) ou correlação.
   - Nested Loop com muitas iterações → índice no join ou outra estratégia.
   - Sort/Hash em disco → `work_mem` ou índice que já entrega ordenado.
   - N+1 na aplicação → join/preload no ORM (avise o Backend).
4. **Corrija** na ordem: reescrita da query → índice (composto na ordem certa: igualdade, depois intervalo, depois ordenação; parcial/cobertura quando útil) → mudança de modelo/cache (com Arquiteto).
5. **Verifique**: novo plano + tempo antes/depois; avalie custo de escrita do índice novo.

## Regras
- Uma mudança por vez, medida.
- Índice novo em tabela grande via migração online (`CONCURRENTLY`).
- Paginação por cursor/keyset em vez de `OFFSET` grande.
- `SELECT` só com colunas necessárias em caminhos quentes.

Saída: nota em `docs/data/otimizacoes.md` (query, plano antes/depois, ação, ganho) + PR/migração.
