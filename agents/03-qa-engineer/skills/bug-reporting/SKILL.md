---
name: bug-reporting
description: Reporta bugs de forma reproduzível, com severidade objetiva e evidência, roteando ao agente correto. Use sempre que um teste falhar por defeito da aplicação ou um comportamento divergir dos critérios de aceite.
---

# Bug Reporting

## Procedimento
1. **Reproduza** pelo menos 2 vezes. Se intermitente, registre a taxa (ex.: 3 em 10).
2. **Isole**: menor sequência de passos; identifique se é frontend, backend, dados ou infra (veja a resposta HTTP, logs, console).
3. **Classifique a severidade** pelo guia do template (`shared/templates/bug-report.md`) — impacto, não esforço.
4. **Preencha o template** e salve em `docs/qa/bugs/BUG-<n>.md`.
5. **Roteie**:
   | Origem provável | Destino |
   |---|---|
   | UI/estado/renderização | `frontend-developer` |
   | API/regra de negócio | `backend-developer` |
   | Query/migração/dados | `data-engineer` |
   | Ambiente/deploy/config | `sre-devops` |
   | Vulnerabilidade | `security-engineer` (+ dev responsável) |
   | Requisito contraditório | `product-manager` |
   | Incerto | `arquiteto-solucoes` |
6. Atualize o board: tarefa volta a EM_ANDAMENTO com o BUG vinculado.
7. Crie o teste de regressão que falha (vai passar quando o bug for corrigido).

## Regras
- Título descreve o sintoma ("Checkout aceita cupom expirado"), não a causa suposta.
- Sem segredos, tokens ou dados pessoais nas evidências.
- Um bug por relatório.
