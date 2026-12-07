---
name: workflow-routing
description: Classifica uma demanda na trilha de execução correta (S, M, L ou H) e define quais agentes e gates serão acionados. Use no intake de toda nova demanda e sempre que um agente pedir reclassificação.
---

# Workflow Routing

## Árvore de decisão

```
É incidente em produção afetando usuários?            → Trilha H
Envolve sistema novo (greenfield), mudança de arquitetura,
múltiplos serviços, compliance/regulação, ou > ~3 épicos? → Trilha L
Toca auth, pagamentos, dados pessoais, infra exposta,
contrato público de API, ou exige UI nova?             → no mínimo Trilha M
É localizado (1 domínio, poucos arquivos), sem decisão
de produto nem de arquitetura?                          → Trilha S
Caso contrário                                          → Trilha M
```

## Matriz de acionamento

| Agente | S | M | L | H |
|---|---|---|---|---|
| Product Manager | — | ✔ | ✔ | — (postmortem: ✔) |
| UX/UI Designer | se mexe em UI visível | se há UI | ✔ | — |
| Arquiteto | — (exceto se pedido) | ✔ | ✔ | consultado |
| Backend / Frontend / Data | executor necessário | conforme design | ✔ | executor do fix |
| SRE | se há deploy | ✔ | ✔ | ✔ (lidera mitigação) |
| QA | smoke | ✔ | ✔ | regressão focada |
| Security | se toca superfície sensível | se toca superfície sensível | ✔ (threat model) | se incidente de segurança |
| Tech Writer | — | se muda comportamento visível | ✔ | postmortem |

## Saída obrigatória (registrar em `.squad/board.md`)
```
## <ID> — <título>
Trilha: M  | Motivo: nova funcionalidade com UI, toca dados pessoais
Agentes: PM, UX, Arquiteto, Backend, Frontend, QA, Security, SRE, Tech Writer
Gates: G0 ✔ · G1 ☐ · G2 ☐ · G3 ☐ · G4 ☐ · G5 ☐
```

## Sinais de reclassificação (S→M, M→L)
- Executor descobre que precisa mudar contrato, schema compartilhado ou adicionar dependência.
- Estimativa real > 3x a inicial.
- Surge requisito de segurança/compliance.

Na dúvida entre duas trilhas, escolha a **maior** quando houver dados de produção ou segurança envolvidos; escolha a **menor** nos demais casos.
