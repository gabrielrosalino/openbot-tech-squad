# BUG-<n>: <Título descritivo — sintoma, não causa>

```yaml
severidade: crítica   # crítica | alta | média | baixa
prioridade: P1        # P0 (agora) | P1 | P2 | P3
tarefa_origem: EPIC-3-T07
reportado_por: qa-engineer
atribuido_a: backend-developer
ambiente: staging     # local | ci | staging | produção
```

## Passos para reproduzir
1. ...
2. ...

## Resultado esperado
<Referenciar o critério de aceite violado.>

## Resultado obtido

## Evidências
- Log / stack trace / screenshot / request-response (sem segredos)
- Teste automatizado que falha: `tests/e2e/...`

## Escopo do impacto
<Quem é afetado, frequência, workaround existente?>

### Guia de severidade
| Severidade | Definição |
|---|---|
| Crítica | Perda de dados, falha de segurança, sistema indisponível, sem workaround |
| Alta | Funcionalidade principal quebrada, workaround difícil |
| Média | Funcionalidade secundária quebrada ou principal com workaround simples |
| Baixa | Cosmético, texto, inconsistência menor |
