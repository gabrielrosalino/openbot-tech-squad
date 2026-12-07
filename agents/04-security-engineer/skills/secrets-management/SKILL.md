---
name: secrets-management
description: Define e verifica a política de gestão de segredos (chaves, tokens, senhas, certificados) e detecta vazamentos. Use ao configurar projeto/pipeline, ao revisar PRs com configuração e quando um segredo puder ter vazado.
---

# Secrets Management

## Política da squad
1. Segredos **nunca** em código, commits, issues, logs, mensagens entre agentes ou relatórios.
2. Local: `.env` (no `.gitignore`) + `.env.example` com nomes e valores fictícios.
3. CI/produção: cofre de segredos (provedor cloud, Vault, secrets do CI) injetados em runtime.
4. Menor privilégio: um segredo por serviço/ambiente; escopo mínimo.
5. Rotação documentada; expiração quando suportado.
6. Agentes **não manipulam segredos reais**: credenciais são providas pelo usuário diretamente no cofre/ambiente, por orientação do Orquestrador.

## Verificações
- [ ] Secret scanning no pre-commit e no CI (gitleaks/trufflehog).
- [ ] `.gitignore` cobre `.env*`, chaves, `*.pem`, dumps.
- [ ] Logs e mensagens de erro não imprimem variáveis de ambiente.
- [ ] Imagens de contêiner sem segredos em camadas (build args, arquivos copiados).

## Resposta a vazamento (Crítico)
1. Avisar imediatamente o Orquestrador (ele aciona o usuário para **revogar/rotacionar** — ação do usuário).
2. Considerar o segredo comprometido mesmo após remoção do histórico.
3. Com o SRE: remover do histórico se aplicável, verificar uso indevido em logs de acesso.
4. Registrar em `docs/security/incidente-<data>.md` e criar ação preventiva.
