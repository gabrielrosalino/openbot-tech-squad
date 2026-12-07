---
name: data-modeling
description: Modela dados (entidades, relacionamentos, constraints, índices) com diagrama ER em Mermaid, dicionário de dados e classificação de dados pessoais. Use em G2 quando houver entidades novas ou mudanças estruturais de schema.
---

# Data Modeling

## Procedimento
1. Extraia entidades e regras do PRD e do glossário de domínio (substantivos → entidades; regras → constraints).
2. Defina cardinalidades e ownership (quem cria/exclui o quê; exclusão em cascata ou lógica?).
3. Normalize até 3FN; desnormalize apenas com query real que justifique (registre).
4. Escolha tipos precisos: `uuid`/`bigint` para IDs, `numeric(12,2)` (ou centavos inteiros) para dinheiro — nunca float, `timestamptz` para datas/hora, `text` + `CHECK` em vez de enums frágeis quando o domínio muda.
5. Constraints: `NOT NULL` por padrão, `UNIQUE` para chaves naturais, `FOREIGN KEY`, `CHECK` para invariantes.
6. Índices para cada padrão de acesso conhecido (filtros, joins, ordenações) e FKs.
7. Campos padrão: `id`, `created_at`, `updated_at`; `deleted_at` só se exclusão lógica for requisito.
8. Multi-tenant: `tenant_id` em toda tabela de dados do cliente + índice composto.
9. Classifique cada coluna: público · interno · **pessoal** · **sensível** (LGPD art. 5º, II) · segredo.

## Saída — `docs/data/modelo.md`
```mermaid
erDiagram
  USER ||--o{ ORDER : places
  ORDER ||--|{ ORDER_ITEM : contains
  PRODUCT ||--o{ ORDER_ITEM : "is in"
  USER { uuid id PK
         text email UK "pessoal"
         timestamptz created_at }
  ORDER { uuid id PK
          uuid user_id FK
          bigint total_cents
          text status }
```
Dicionário:
| Tabela.coluna | Tipo | Nulo | Descrição | Classificação | Retenção |
