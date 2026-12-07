---
name: user-flow-mapping
description: Mapeia jornadas e fluxos de usuário em Mermaid, incluindo caminhos de erro, retorno e permissões. Use ao receber stories com interface, antes de desenhar telas.
---

# User Flow Mapping

## Procedimento
1. Para cada story, identifique: ator, ponto de entrada, objetivo, saída de sucesso.
2. Desenhe o fluxo em Mermaid `flowchart`: telas = retângulos, decisões = losangos, sistema = paralelogramo/sub-rotina.
3. Inclua obrigatoriamente: erro de validação, falha do servidor, sessão expirada, sem permissão, cancelamento/voltar.
4. Conte passos até o objetivo; se > 5 interações para uma tarefa frequente, simplifique.
5. Valide com o PM (1 rodada) que o fluxo cobre todos os critérios de aceite.

## Exemplo
```mermaid
flowchart TD
  A[Tela: Carrinho] -->|Finalizar| B{Logado?}
  B -- não --> L[Tela: Login] --> B
  B -- sim --> C[Tela: Endereço]
  C --> D[Tela: Pagamento]
  D -->|Pagar| E[/Processa pagamento/]
  E -- aprovado --> F[Tela: Confirmação]
  E -- recusado --> G[Erro: Pagamento recusado<br/>tentar outro cartão] --> D
  E -- timeout --> H[Erro: Não confirmamos<br/>não cobre de novo] --> I[Tela: Status do pedido]
```

## Saída
`docs/design/fluxos/<EPIC>-<fluxo>.md` com: objetivo, diagrama, lista de telas envolvidas (vira índice das specs), notas de decisão.
