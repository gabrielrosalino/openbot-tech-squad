---
name: database-migrations
description: Escreve migrações de schema seguras, versionadas e reversíveis, com estratégia de zero downtime. Use sempre que precisar criar ou alterar tabelas, colunas, índices ou constraints.
---

# Database Migrations

## Regras
1. Toda mudança de schema é uma migração versionada na ferramenta do projeto (Prisma, Drizzle, Alembic, Flyway, golang-migrate…). Nunca altere o banco manualmente.
2. Migração tem `up` **e** `down` (ou documenta por que não é reversível → exige aprovação do Data Engineer e do Orquestrador).
3. Migrações aplicadas são imutáveis; corrija com uma nova.
4. Revisão do **Data Engineer** obrigatória para: tabelas grandes, índices, mudanças de tipo, constraints, dados.

## Padrão expand/contract (zero downtime)
| Mudança | Passos |
|---|---|
| Renomear coluna | 1) adicionar nova · 2) escrever em ambas · 3) backfill · 4) ler da nova · 5) remover antiga (release seguinte) |
| Coluna NOT NULL nova | 1) adicionar nullable com default · 2) backfill · 3) aplicar NOT NULL |
| Remover coluna | 1) parar de usar no código (deploy) · 2) remover em migração posterior |
| Índice em tabela grande | `CREATE INDEX CONCURRENTLY` (Postgres) ou equivalente online |

## Checklist
- [ ] Testada localmente: `up`, `down`, `up` novamente.
- [ ] Backfill em lotes para tabelas grandes (não travar).
- [ ] Sem `DROP`/`TRUNCATE`/`DELETE` em massa sem aprovação explícita (ação destrutiva → usuário via Orquestrador).
- [ ] Seeds/fixtures atualizados.
- [ ] PR descreve impacto e tempo estimado de execução.
