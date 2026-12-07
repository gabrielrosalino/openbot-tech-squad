# Task Brief — Delegação

> Usado por qualquer agente que delega trabalho. Salvar em `.squad/handoffs/<TASK-ID>-<de>-<para>.md`.

```yaml
task_id: EPIC-3-T07
tipo: delegação
de: arquiteto-solucoes
para: backend-developer
trilha: M            # S | M | L | H
prioridade: alta     # crítica | alta | média | baixa
complexidade: M      # S | M | L
```

## Objetivo
<Uma frase: o que deve existir quando a tarefa terminar.>

## Contexto
<Por que isso importa, onde se encaixa no épico, decisões anteriores relevantes.>

## Entradas (artefatos a ler)
- `docs/product/EPIC-3.md` — critérios de aceite
- `docs/api/auth.openapi.yaml` — contrato aprovado
- `docs/adr/ADR-0004-*.md`

## Critérios de aceite
- [ ] Dado ..., quando ..., então ...
- [ ] ...

## Restrições
- Não alterar o contrato de API sem escalar ao Arquiteto.
- Stack: <...>
- Diretórios permitidos para escrita: <...>

## Saída esperada
- Código em `src/...`, testes em `tests/...`
- PR aberto na branch `feat/EPIC-3-T07-...`
- Entrega formal usando `shared/templates/entrega.md`

## Orçamento
- Tentativas máximas antes de escalar: 3
- Prazo/ordem na fila: <...>
