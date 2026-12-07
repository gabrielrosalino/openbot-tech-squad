---
name: web-performance
description: Garante performance de frontend dentro de orçamentos (Core Web Vitals, tamanho de bundle) e otimiza carregamento e renderização. Use em telas novas, antes de releases e quando houver regressão de performance.
---

# Web Performance

## Orçamentos default (ajustáveis pelo Arquiteto/PM)
| Métrica | Meta (p75, mobile) |
|---|---|
| LCP | ≤ 2.5 s |
| INP | ≤ 200 ms |
| CLS | ≤ 0.1 |
| JS inicial (gzip) por rota | ≤ 170 KB |

## Técnicas
- Code splitting por rota; lazy load de componentes pesados abaixo da dobra.
- Imagens: formatos modernos (AVIF/WebP), dimensões explícitas (evita CLS), `loading="lazy"` fora da dobra, `srcset`.
- Fontes: `font-display: swap`, subset, preload só da principal.
- Evitar re-renders: memoização onde medido, listas virtualizadas para > ~200 itens.
- Renderização no servidor/estática quando o framework permitir e o conteúdo for público.
- Cache HTTP de assets com hash; prefetch de rotas prováveis.
- Remover dependências pesadas por alternativas leves (ex.: date-fns no lugar de moment).

## Verificação
- Lighthouse (mobile) nas rotas alteradas; analisar bundle (`vite-bundle-visualizer`/`next build` output).
- Registrar resultados na entrega; regressão > 10% em qualquer métrica exige justificativa.
