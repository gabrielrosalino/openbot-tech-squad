---
name: wireframe-spec
description: Produz especificações de tela legíveis por agentes (layout, componentes, estados, responsividade, microcopy, interações) e mockups estáticos quando útil. Use após o fluxo aprovado, para cada tela que o Frontend vai implementar.
---

# Wireframe Spec

## Template — `docs/design/telas/<EPIC>-<tela>.md`
```markdown
# Tela: <nome>  ·  Rota sugerida: /checkout/pagamento
## Objetivo do usuário nesta tela
## Story/critérios relacionados: US-3 (cenários 1–4)

## Layout (mobile-first)
- Header: título "Pagamento", botão voltar
- Corpo:
  1. Resumo do pedido (componente: OrderSummary, colapsável no mobile)
  2. Formulário de cartão (Input×4, Checkbox "salvar cartão")
  3. Botão primário "Pagar R$ {total}" (largura total no mobile)
- Breakpoints: ≥ 768px → duas colunas (form 2/3, resumo 1/3)

## Estados
| Estado | Comportamento |
|---|---|
| Carregando | Skeleton no resumo; botão desabilitado |
| Vazio | (n/a — carrinho vazio redireciona) |
| Erro de validação | Mensagem abaixo do campo, foco no 1º campo inválido |
| Erro do servidor | Alerta no topo: "Não foi possível processar. Nada foi cobrado." |
| Sucesso | Redireciona para Confirmação |
| Enviando | Botão com spinner, texto "Processando…", bloqueia duplo envio |

## Microcopy
| Elemento | Texto |
## Interações e validações (cliente)
## Acessibilidade
- Ordem de foco, rótulos, anúncios de erro (aria-live)
## Tokens/componentes usados
## Mockup (opcional): ./mockups/pagamento.html
```

## Regras
- Use nomes de componentes do design system.
- Toda ação tem feedback; toda espera tem indicador.
- Mockups HTML/CSS usam os tokens; são referência visual, não código de produção.
