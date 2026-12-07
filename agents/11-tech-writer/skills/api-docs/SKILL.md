---
name: api-docs
description: Gera documentação de API legível e com exemplos funcionais a partir do contrato OpenAPI/GraphQL. Use quando um contrato de API é criado ou alterado.
---

# API Docs

## Procedimento
1. Fonte da verdade: `docs/api/*.openapi.yaml` (do Arquiteto/Backend). Nunca documente divergindo do contrato — se o código diverge do contrato, reporte ao Arquiteto.
2. Gere a referência automática quando possível (Redoc/Scalar/Swagger UI) e escreva por cima o **guia** humano.
3. Guia — `docs/api/guia.md`:
   - Visão geral e URL base por ambiente.
   - Autenticação (como obter e enviar token) — com exemplo.
   - Convenções: paginação, formato de erro, idempotência, rate limit, versionamento.
   - "Primeiros passos": fluxo ponta a ponta em 3–5 chamadas com `curl`.
   - Tabela de erros comuns e como resolver.
4. Valide os exemplos contra um ambiente local/staging quando disponível.

## Exemplo de bloco
```markdown
### Criar pedido
`POST /v1/orders` — requer `Authorization: Bearer <token>` e `Idempotency-Key`.

curl -X POST https://api.exemplo.com/v1/orders \
  -H "Authorization: Bearer $TOKEN" \
  -H "Idempotency-Key: 2f1c..." \
  -H "Content-Type: application/json" \
  -d '{"items":[{"sku":"ABC-1","qty":2}]}'

Resposta `201`: { "id": "ord_123", "status": "pending", ... }
Erros: `422` item inválido · `409` chave de idempotência reutilizada com corpo diferente
```
