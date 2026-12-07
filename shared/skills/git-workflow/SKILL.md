---
name: git-workflow
description: Convenções de branch, commit, pull request e merge da squad. Use sempre que for criar branch, commitar, abrir ou revisar PR.
---

# Git Workflow

## Branches
- `main`: sempre implantável. Proteção: merge apenas via PR com review aprovado e CI verde.
- Branches de trabalho: `<tipo>/<task-id>-<slug>` — tipos: `feat`, `fix`, `refactor`, `chore`, `docs`, `test`, `infra`, `hotfix`.
- Branches curtas (idealmente < 2 dias de trabalho). Rebase em `main` antes de pedir review.

## Commits
- Conventional Commits: `tipo(escopo): descrição imperativa [TASK-ID]`.
- Commits pequenos e coesos; um commit não mistura refatoração com mudança de comportamento.
- Nunca commitar: segredos, `.env`, credenciais, dumps de banco, artefatos de build, `node_modules`.

## Pull Request
Descrição obrigatória:
```
## O que / Por quê
## Tarefa: <TASK-ID>
## Como testar
## Checklist
- [ ] Testes adicionados/atualizados e passando
- [ ] Lint/format ok
- [ ] Sem segredos no diff
- [ ] Docs/contrato atualizados se aplicável
- [ ] Migrações reversíveis (se houver)
```

## Revisão
| Tipo de mudança | Revisor obrigatório |
|---|---|
| Código de aplicação comum | Par do mesmo domínio ou Arquiteto |
| Mudança estrutural / novo módulo / dependência nova | Arquiteto |
| Auth, criptografia, dados pessoais, pagamentos | + Security Engineer |
| Migração de banco | + Data Engineer |
| Pipeline, IaC, Dockerfile | SRE |

O autor nunca aprova o próprio PR. Merge via squash, mensagem final em Conventional Commits.
