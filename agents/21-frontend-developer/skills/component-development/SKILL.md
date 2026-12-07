---
name: component-development
description: Implementa componentes de UI fiéis à spec, acessíveis, tipados e baseados em tokens do design system. Use ao criar ou alterar telas e componentes.
---

# Component Development

## Procedimento
1. Leia a spec da tela e identifique componentes do design system já existentes. Reutilize antes de criar.
2. Converta tokens (`docs/design/design-system/tokens.json`) em tema/CSS variables uma única vez; componentes só referenciam tokens.
3. Implemente de baixo para cima: componentes base → compostos → tela.
4. Para cada componente:
   - Props tipadas, com defaults sensatos; sem props "faz-tudo".
   - Todos os estados da spec: padrão, hover, foco, ativo, desabilitado, carregando, erro.
   - HTML semântico (`button`, `a`, `label`, `nav`, `main`, headings em ordem).
   - Acessível por teclado; foco visível; rótulos associados.
   - Responsivo mobile-first nos breakpoints da spec.
5. Compare visualmente com a spec/mockup (screenshot headless) antes de pedir design review.

## Regras
- Sem valores mágicos (`#3a7bd5`, `13px`) — use tokens.
- Sem lógica de negócio em componentes de apresentação; separe container/apresentação ou use hooks.
- Microcopy exatamente como na spec (ou i18n keys, se o projeto usar).
- Imagens com `alt` conforme spec; ícones decorativos com `aria-hidden`.
- Não use `dangerouslySetInnerHTML`/`v-html` com conteúdo não sanitizado.

## Saída
Componentes + testes + (opcional) stories do Storybook quando o projeto usa.
