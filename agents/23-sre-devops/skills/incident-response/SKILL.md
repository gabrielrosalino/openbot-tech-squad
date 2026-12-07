---
name: incident-response
description: Conduz resposta a incidentes de produção — triagem de severidade, mitigação, comunicação e postmortem sem culpados. Use quando houver alerta crítico, indisponibilidade, degradação relevante ou suspeita de incidente de segurança (trilha H).
---

# Incident Response

## Severidade
| Sev | Critério | Resposta |
|---|---|---|
| SEV1 | Indisponibilidade total, perda/vazamento de dados, falha de segurança ativa | Imediata; Orquestrador avisa o usuário já |
| SEV2 | Funcionalidade principal degradada para muitos usuários | Imediata; atualização ao Orquestrador a cada 30 min |
| SEV3 | Degradação parcial com workaround | Horário comercial |

## Fluxo
1. **Declarar**: abrir `docs/postmortems/INC-<data>-<slug>.md` com hora de início, sintomas, severidade. Avisar o Orquestrador.
2. **Mitigar primeiro** (parar o sangramento): rollback do último deploy, desligar feature flag, escalar recursos, desviar tráfego, modo degradado. Não investigar causa raiz antes de mitigar.
3. **Coordenar**: acionar Backend/Frontend/Data conforme a origem; Security se houver suspeita de ataque/vazamento (preservar evidências: não apagar logs).
4. **Comunicar**: linha do tempo atualizada no documento; Orquestrador informa o usuário.
5. **Resolver**: fix definitivo segue trilha H (Dev → QA regressão focada → deploy).
6. **Postmortem** (até 2 entregas após): sem culpados.

## Template de postmortem
```markdown
# INC-<data>: <título>
Severidade · Duração · Impacto (usuários, dados, $)
## Linha do tempo (UTC)
## Causa raiz (5 porquês)
## O que funcionou / o que não funcionou
## Ações (dono, prazo) — prevenção, detecção, mitigação
```
Ações viram tarefas no board, priorizadas pelo PM/Orquestrador.
