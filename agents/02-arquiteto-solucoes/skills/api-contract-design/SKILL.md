---
name: api-contract-design
description: Define contratos de API (OpenAPI/GraphQL/AsyncAPI) e schemas de eventos versionados, antes da implementação, para permitir desenvolvimento paralelo de frontend e backend. Use em G2 ou quando um contrato precisa mudar.
---

# API Contract Design

## Princípios
- **Contract-first**: o contrato é escrito e aprovado antes do código. Frontend usa mocks gerados dele; Backend implementa contra ele; QA testa contra ele.
- **REST** por padrão para CRUD/recursos; **GraphQL** quando múltiplos clientes precisam de shapes muito diferentes; **eventos (AsyncAPI)** para integração assíncrona entre módulos/serviços.
- Versionamento: `/v1/` no path (REST) ou campos aditivos (GraphQL). Mudança breaking = nova versão + período de convivência.

## Checklist REST (OpenAPI 3.1 em `docs/api/<dominio>.openapi.yaml`)
- [ ] Recursos no plural, substantivos: `/v1/orders/{orderId}`.
- [ ] Métodos corretos e idempotência (PUT/DELETE idempotentes; POST com `Idempotency-Key` quando envolve pagamento/efeitos externos).
- [ ] Paginação padronizada (cursor preferido): `?limit=&cursor=` → `{ data: [], next_cursor }`.
- [ ] Formato de erro único (RFC 9457 Problem Details):
  ```json
  { "type": "https://.../errors/validation", "title": "Dados inválidos",
    "status": 422, "detail": "...", "errors": [{ "field": "email", "code": "invalid" }] }
  ```
- [ ] Códigos HTTP: 200/201/204, 400, 401, 403, 404, 409, 422, 429, 500.
- [ ] Autenticação declarada em `securitySchemes`; autorização descrita por endpoint.
- [ ] Exemplos de request/response em cada operação (viram mocks e testes).
- [ ] Campos com tipos, formatos (`date-time`, `uuid`, `email`), obrigatoriedade e limites.
- [ ] Nada de dados sensíveis desnecessários nas respostas.

## Processo de mudança
1. Proposta de mudança no arquivo + nota "BREAKING" ou "ADITIVA".
2. Notificar consumidores (Frontend, outros serviços) e QA.
3. Breaking → nova versão + ADR.

## Saída
Arquivo de contrato validado (lint OpenAPI, ex.: Spectral/Redocly) + entrega listando endpoints e consumidores.
