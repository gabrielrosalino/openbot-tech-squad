---
name: deploy-release
description: Executa releases com estratégia segura (rolling, blue-green, canary, feature flags), checklist pré-deploy, verificação pós-deploy e rollback. Use para qualquer deploy em staging ou produção e para aprovar o gate G5.
---

# Deploy & Release

## Checklist pré-deploy (G5)
- [ ] G4 aprovado (QA) e Security sign-off quando aplicável.
- [ ] Pipeline verde no commit exato a ser implantado.
- [ ] Migrações compatíveis com a versão anterior (expand/contract) e testadas.
- [ ] Plano de rollback definido (versão anterior da imagem + reversão de flags; migrações não destrutivas).
- [ ] Observabilidade e alertas do que está sendo lançado.
- [ ] Changelog/release notes prontos (Tech Writer).
- [ ] Confirmação do usuário registrada se: primeiro deploy em produção, mudança destrutiva, custo novo.
- [ ] Janela adequada (evitar sextas à noite sem necessidade).

## Estratégias
| Situação | Estratégia |
|---|---|
| Serviço stateless comum | Rolling update com readiness checks |
| Mudança de risco alto | Canary (5% → 25% → 100%) com análise de métricas entre etapas |
| Troca de infraestrutura | Blue-green |
| Funcionalidade incompleta/arriscada | Feature flag (deploy ≠ release) |

## Pós-deploy (primeiros 15–30 min)
1. Smoke tests automáticos.
2. Comparar taxa de erro e latência com a linha de base.
3. Degradação além do limiar → **rollback imediato**, depois investigação. Informe o Orquestrador.

## Registro
`docs/runbooks/releases.md`: versão, data, commit, estratégia, resultado, rollback (s/n).
