---
name: accessibility-wcag
description: Aplica e verifica requisitos WCAG 2.1 nível AA em designs e implementações. Use ao especificar telas, criar componentes e no design review.
---

# Accessibility (WCAG 2.1 AA)

## Checklist de design
- [ ] Contraste: texto normal ≥ 4.5:1; texto grande (≥ 24px ou 18.66px bold) ≥ 3:1; componentes de UI e foco ≥ 3:1.
- [ ] Cor não é o único meio de informação (erro = cor + ícone + texto).
- [ ] Alvo de toque ≥ 44×44px (mobile).
- [ ] Foco visível em todo elemento interativo.
- [ ] Ordem de leitura/foco lógica.
- [ ] Todo campo tem rótulo visível (placeholder não é rótulo).
- [ ] Mensagens de erro específicas e associadas ao campo.
- [ ] Imagens informativas com texto alternativo definido na spec; decorativas marcadas como tal.
- [ ] Conteúdo funciona com zoom de 200% e em 320px de largura sem scroll horizontal.
- [ ] Animações respeitam `prefers-reduced-motion`; nada pisca > 3x/s.

## Checklist de implementação (design review)
- [ ] Navegável somente por teclado (Tab, Shift+Tab, Enter, Espaço, Esc em modais).
- [ ] Modais prendem e devolvem o foco.
- [ ] HTML semântico (button, nav, main, h1–h6 em ordem) antes de ARIA.
- [ ] Atualizações dinâmicas anunciadas (`aria-live`).
- [ ] Resultado do axe-core sem violações sérias/críticas.

Violação de contraste ou teclado = reprovação no design review.
