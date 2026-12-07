---
name: observability
description: Implementa logs estruturados, métricas, traces, health checks, SLOs e alertas acionáveis. Use ao preparar qualquer serviço para staging/produção e ao revisar a operabilidade de uma feature.
---

# Observability

## Mínimo obrigatório por serviço (requisito de G5)
- [ ] **Health checks**: `/healthz` (liveness, sem dependências) e `/readyz` (readiness, checa dependências críticas).
- [ ] **Logs estruturados** (JSON) com `timestamp`, `level`, `service`, `request_id`/`trace_id`, mensagem; sem dados pessoais/segredos.
- [ ] **Métricas RED** por endpoint: Rate, Errors, Duration (histograma) + métricas de saturação (CPU, memória, conexões de banco, fila).
- [ ] **Tracing** distribuído (OpenTelemetry) entre serviços e para chamadas externas.
- [ ] **Dashboard** do serviço: visão RED + dependências + deploys marcados.

## SLOs e alertas
1. Defina SLIs pelo usuário: disponibilidade (% de requisições não-5xx), latência (p95/p99), freshness (pipelines).
2. SLO default: 99.5% disponibilidade mensal, p95 < 500 ms (ajuste com Arquiteto/PM).
3. Alerte por **burn rate** do error budget (rápido: 2%/1h; lento: 5%/6h), não por CPU alta isolada.
4. Todo alerta tem: severidade, link para dashboard e **runbook** em `docs/runbooks/`.
5. Alerta que não exige ação é removido ou vira dashboard.

## Template de runbook — `docs/runbooks/<alerta>.md`
```markdown
# Alerta: <nome>
Significado · Impacto no usuário · Dashboards
## Diagnóstico (passos/comandos)
## Mitigação (passos, incluindo rollback)
## Escalonamento
```
