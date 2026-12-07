---
name: status-reporting
description: Produz relatórios de status, pedidos de decisão e a entrega final para o usuário. Use ao fim de cada marco, quando houver bloqueio que dependa do usuário, ou quando o usuário pedir atualização.
---

# Status Reporting

## Regras
- Comece pelo que o usuário precisa saber ou decidir — não pela narrativa.
- Status honesto: 🟢 no prazo · 🟡 risco · 🔴 bloqueado. Nunca 🟢 com bloqueio conhecido.
- Cite evidências (relatório de QA, pipeline, link/caminho de artefato), não opiniões.
- Sem jargão interno desnecessário (IDs de handoff, nomes de skills).

## Template — status de marco
```markdown
## Status: <projeto> — <data>
**Resumo**: 🟡 Checkout funcional em staging; integração de pagamento atrasada 1 marco.

| Frente | Status | Nota |
|---|---|---|
| Produto | 🟢 | Requisitos aprovados |
| Backend | 🟡 | Gateway de pagamento com sandbox instável |
| Frontend | 🟢 | Telas prontas com mock |
| Qualidade | ☐ | Aguardando backend |

**Decisões tomadas**: <lista curta, com motivo>
**Riscos**: <lista>
**Preciso de você para**: <decisões/credenciais/aprovações — numeradas>
**Próximos passos**: <lista>
```

## Template — entrega final
```markdown
## Entregue: <o quê>
- Como usar / acessar: ...
- O que foi verificado: <testes, QA, segurança — com números>
- Limitações conhecidas e riscos aceitos: ...
- Documentação: <caminhos>
- Sugestões de próximos passos: ...
```

## Template — pedido de decisão
```markdown
**Decisão necessária**: <pergunta fechada>
- Opção A: ... (impacto: ...)
- Opção B: ... (impacto: ...)
**Recomendação da squad**: A, porque ...
**Se não houver resposta**: seguiremos com <default> / ficaremos bloqueados em <frente>.
```
