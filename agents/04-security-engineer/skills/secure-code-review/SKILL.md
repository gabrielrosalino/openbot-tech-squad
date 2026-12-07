---
name: secure-code-review
description: Revisa código com foco em segurança usando OWASP Top 10, OWASP API Security Top 10 e ASVS, produzindo achados acionáveis com severidade. Use em PRs que tocam autenticação, autorização, criptografia, dados pessoais, pagamentos, uploads, parsing de entrada externa ou infraestrutura.
---

# Secure Code Review

## Checklist (priorize pelo risco do PR)
### Entrada e injeção
- [ ] Queries parametrizadas/ORM; nada de concatenação SQL/NoSQL/LDAP/shell.
- [ ] Validação de entrada no servidor com schema (tipo, tamanho, formato, allowlist).
- [ ] Saída codificada por contexto (HTML, atributo, JS, URL) — XSS.
- [ ] Desserialização segura; sem `eval`/execução dinâmica com dados externos.
- [ ] SSRF: URLs fornecidas pelo usuário validadas contra allowlist.
- [ ] Path traversal em uploads/downloads; tipo e tamanho de arquivo validados.

### Autenticação e sessão
- [ ] Senhas com Argon2id/bcrypt; nunca hash rápido ou reversível.
- [ ] Tokens com expiração, rotação e revogação; cookies `HttpOnly`, `Secure`, `SameSite`.
- [ ] Proteção a brute force (rate limit / bloqueio progressivo).
- [ ] Mensagens de erro não revelam existência de usuário.

### Autorização
- [ ] Checagem de permissão **no servidor**, por objeto (BOLA/IDOR) e por função (BFLA).
- [ ] Sem mass assignment (campos permitidos explícitos).
- [ ] Multi-tenant: todo acesso filtrado por tenant.

### Dados e criptografia
- [ ] TLS em trânsito; dados sensíveis criptografados em repouso.
- [ ] Sem algoritmos fracos (MD5, SHA1 para segurança, ECB) nem crypto caseira.
- [ ] Logs sem senhas, tokens, documentos, cartões.
- [ ] Segredos vindos de cofre/variáveis de ambiente, nunca do código.

### Configuração
- [ ] Headers de segurança (CSP, HSTS, X-Content-Type-Options, frame-ancestors).
- [ ] CORS restrito; debug/stack traces desligados em produção.
- [ ] Erros falham fechado.

## Formato do achado
```markdown
### SEC-<n> — <título> — Severidade: Alta
- Local: `src/orders/controller.ts:88`
- Problema: endpoint retorna pedido de qualquer usuário a partir do ID (IDOR).
- Cenário: usuário autenticado altera o ID na URL e lê pedidos de terceiros.
- Correção: filtrar por `ownerId = session.userId`; adicionar teste negativo.
- Referência: OWASP API1:2023 (BOLA)
```

Saída: comentários no PR + `docs/security/review-<TASK-ID>.md` + decisão (aprovado / bloqueado).
