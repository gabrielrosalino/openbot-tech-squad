---
name: threat-modeling
description: Produz threat model STRIDE com fronteiras de confiança, ameaças priorizadas e mitigações obrigatórias. Use no design (G2) de sistemas novos ou funcionalidades que tocam autenticação, pagamentos, dados pessoais, uploads, APIs públicas ou infraestrutura exposta.
---

# Threat Modeling (STRIDE)

## Procedimento
1. **Escopo**: leia a visão de arquitetura e o contrato de API. Liste ativos (dados pessoais, credenciais, dinheiro, disponibilidade).
2. **Diagrama de fluxo de dados** em Mermaid, marcando **fronteiras de confiança** (internet ↔ app, app ↔ banco, app ↔ terceiros).
3. **STRIDE por elemento/fluxo**:
   | Ameaça | Pergunta | Mitigações típicas |
   |---|---|---|
   | **S**poofing | Alguém pode se passar por outro? | Auth forte, MFA, validação de tokens, mTLS |
   | **T**ampering | Dados podem ser alterados? | Validação no servidor, assinatura, integridade, queries parametrizadas |
   | **R**epudiation | Ações podem ser negadas? | Logs de auditoria imutáveis |
   | **I**nformation disclosure | Dados vazam? | AuthZ por objeto, criptografia, minimização, erros genéricos |
   | **D**enial of service | Dá para derrubar? | Rate limiting, limites de payload, timeouts, filas |
   | **E**levation of privilege | Dá para ganhar permissão? | Menor privilégio, checagem de papel no servidor, sandbox |
4. **Priorize**: probabilidade × impacto → Crítica/Alta/Média/Baixa.
5. **Mitigações obrigatórias**: para Crítica/Alta, viram requisitos no design (Arquiteto) e critérios de aceite (PM/QA).
6. **Privacidade (LGPD)**: inventário de dados pessoais, finalidade, retenção, quem acessa, como atender pedido de exclusão.

## Template — `docs/security/threat-model-<EPIC>.md`
```markdown
# Threat Model — <escopo>
## Ativos
## DFD com fronteiras de confiança (Mermaid)
## Ameaças
| ID | Elemento | STRIDE | Cenário | Severidade | Mitigação | Dono | Status |
## Requisitos de segurança derivados
## Inventário de dados pessoais
## Riscos residuais
```
