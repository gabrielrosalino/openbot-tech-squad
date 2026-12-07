---
name: api-implementation
description: Implementa endpoints e regras de negócio de backend aderentes ao contrato OpenAPI, com validação, autorização, tratamento de erros, idempotência e observabilidade. Use ao implementar ou alterar qualquer endpoint, serviço ou integração.
---

# API Implementation

## Estrutura em camadas (default; siga o padrão do projeto se diferente)
```
handler/controller  → parsing, validação de entrada (schema), autenticação, mapeamento HTTP
service/use-case    → regra de negócio, autorização por recurso, transações
repository/gateway  → acesso a dados e serviços externos
```
Regra de negócio nunca no controller; SQL nunca no service.

## Checklist por endpoint
- [ ] Request validado por schema derivado do contrato (zod/pydantic/etc.); rejeita campos desconhecidos.
- [ ] Autenticação exigida conforme `securitySchemes`.
- [ ] Autorização por objeto (o recurso pertence ao usuário/tenant?).
- [ ] Respostas e códigos HTTP exatamente como no contrato.
- [ ] Erros no formato Problem Details; sem stack trace ao cliente.
- [ ] Operações com efeito externo (pagamento, e-mail) idempotentes (`Idempotency-Key`).
- [ ] Transação envolvendo múltiplas escritas.
- [ ] Paginação em listagens; limite máximo de `limit`.
- [ ] Sem N+1 (verificar queries geradas pelo ORM).
- [ ] Log estruturado com `request_id`, sem dados sensíveis.
- [ ] Testes: caminho feliz, validação, não autorizado, não encontrado, conflito.

## Integrações externas
- Timeout explícito em toda chamada; retry com backoff exponencial + jitter apenas em operações idempotentes.
- Circuit breaker/fallback quando a dependência é crítica.
- Cliente encapsulado em um gateway (facilita mock em teste).
- Credenciais via variáveis de ambiente.

## Verificação antes de entregar
Rodar e citar: testes (unit + integração), lint, type-check, validação de contrato (se houver ferramenta).
