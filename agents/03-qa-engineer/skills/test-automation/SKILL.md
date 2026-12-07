---
name: test-automation
description: Escreve testes automatizados e2e, de contrato e de regressão estáveis e legíveis. Use ao implementar casos do plano de testes ou ao transformar um bug em teste de regressão.
---

# Test Automation

## Ferramentas default (ajuste à stack do ADR)
| Tipo | Default |
|---|---|
| E2E web | Playwright |
| Contrato HTTP | Schemathesis / Dredd / validação OpenAPI no cliente de teste |
| API funcional | Cliente HTTP da stack (supertest, httpx, etc.) |
| Carga | k6 |
| Acessibilidade | axe-core (via Playwright) |

## Regras de estabilidade
- Seletores por papel/rótulo acessível (`getByRole`, `getByLabel`), nunca CSS frágil ou XPath posicional.
- Sem `sleep` fixo: espere por condições (elemento visível, resposta de rede).
- Cada teste cria e limpa os próprios dados; independência total de ordem.
- Sem dependência de serviços externos reais em CI — use sandbox ou mocks no limite do sistema.
- Teste instável (flaky) é bug: corrija ou coloque em quarentena com BUG aberto — nunca ignore em silêncio.

## Estrutura
- Arrange / Act / Assert claros; nome do teste = comportamento (`deve recusar login após 5 tentativas`).
- Um bug corrigido → um teste de regressão com o ID: `tests/regression/BUG-41.spec.ts`.
- Page Objects / helpers para fluxos repetidos.

## Execução e evidência
- Rode localmente antes de declarar pronto; cite o comando e o resultado.
- Em falha, anexe trace/screenshot/vídeo (Playwright trace) ao bug.
