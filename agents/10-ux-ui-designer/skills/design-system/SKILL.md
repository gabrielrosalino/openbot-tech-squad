---
name: design-system
description: Cria e mantém o design system — tokens (cor, tipografia, espaçamento, raio, sombra, movimento), componentes com variantes e estados, e padrões de interação. Use no início de produtos com UI ou quando uma tela precisa de componente/padrão ainda inexistente.
---

# Design System

## Tokens — `docs/design/design-system/tokens.json`
Estrutura em duas camadas (primitivos → semânticos). Componentes usam **apenas tokens semânticos**.
```json
{
  "primitive": {
    "color": { "blue-600": "#2563EB", "gray-900": "#111827", "red-600": "#DC2626" },
    "space": { "1": "4px", "2": "8px", "3": "12px", "4": "16px", "6": "24px", "8": "32px" },
    "radius": { "sm": "4px", "md": "8px", "full": "9999px" },
    "font": { "size-sm": "14px", "size-md": "16px", "size-lg": "20px" }
  },
  "semantic": {
    "color": {
      "bg.surface": "{primitive.color.white}",
      "text.primary": "{primitive.color.gray-900}",
      "action.primary": "{primitive.color.blue-600}",
      "feedback.error": "{primitive.color.red-600}"
    }
  }
}
```
Suporte a tema escuro = conjunto alternativo de tokens semânticos, mesmos nomes.

## Componentes — `docs/design/design-system/componentes.md`
Para cada componente:
- Propósito e quando **não** usar.
- Anatomia (partes).
- Variantes (primário, secundário, perigo…) e tamanhos.
- Estados: padrão, hover, foco, ativo, desabilitado, carregando, erro.
- Acessibilidade: papel ARIA, teclado, rótulo.
- Tokens usados.

## Regras
- Reutilize antes de criar. Componente novo exige ≥ 2 usos previstos.
- Escala de espaçamento base 4/8px; tipografia com no máximo 5–6 tamanhos.
- Todos os pares texto/fundo validados para contraste AA.
- Mudança em token/componente existente → avisar o Frontend (impacto global).
