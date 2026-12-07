---
name: frontend-testing
description: Escreve testes de componentes e de integração de frontend centrados no usuário, com mocks do contrato de API. Use ao implementar ou alterar componentes, hooks e telas.
---

# Frontend Testing

## Ferramentas default
Vitest/Jest + Testing Library + MSW + axe (jest-axe/vitest-axe). E2E é do QA (Playwright).

## O que testar
| Alvo | Como |
|---|---|
| Lógica pura (formatadores, validações) | Unit |
| Componentes | Renderizar e interagir como usuário (`getByRole`, `userEvent`) |
| Telas | Integração com MSW simulando respostas do contrato: sucesso, vazio, 422, 500 |
| Acessibilidade | `axe` sem violações no render de cada tela |

## Regras
- Consulte elementos por papel/rótulo/texto visível — nunca por classe CSS ou estrutura.
- Teste comportamento, não implementação (sem verificar estado interno ou chamadas de hook).
- Cada estado da spec (carregando, vazio, erro, sucesso) tem um teste.
- Bug corrigido = teste de regressão.
- Sem snapshots gigantes; snapshot só para saída pequena e estável.

## Antes de entregar
Execute testes, lint, type-check **e build de produção**; cite comandos e resultados.
