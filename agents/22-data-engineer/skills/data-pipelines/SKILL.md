---
name: data-pipelines
description: Projeta e implementa pipelines de dados (ETL/ELT, importações, sincronizações, camadas analíticas) idempotentes, observáveis e com qualidade de dados verificada. Use quando o projeto exigir mover, transformar ou agregar dados entre sistemas.
---

# Data Pipelines

## Princípios
- **Idempotência**: reprocessar o mesmo intervalo produz o mesmo resultado (upsert por chave natural, partições substituíveis).
- **Incremental** por padrão (watermark por `updated_at`/CDC); carga completa só quando pequena.
- **Contratos de dados**: schema de entrada validado; mudanças incompatíveis falham alto.
- **Observabilidade**: linhas lidas/escritas/rejeitadas, duração, atraso (freshness) — métricas expostas ao SRE.
- **Separação de camadas**: bruto (raw) → limpo (staging) → modelado (marts).

## Checklist
- [ ] Origem, destino, frequência e SLA de atualização definidos.
- [ ] Tratamento de registros inválidos (quarentena + contagem), sem descartar silenciosamente.
- [ ] Testes de qualidade: unicidade, não nulos, integridade referencial, faixas válidas (dbt tests/Great Expectations ou equivalente).
- [ ] Retentativas com backoff; alerta em falha.
- [ ] Dados pessoais: minimização, mascaramento/pseudonimização em camadas analíticas.
- [ ] Backfill documentado e testado.
- [ ] Credenciais via cofre/ambiente.

## Ferramentas (escolher com o Arquiteto conforme porte)
Script agendado + SQL (pequeno) · dbt (transformações SQL) · Airflow/Dagster/Prefect (orquestração) · serviços gerenciados do provedor.
