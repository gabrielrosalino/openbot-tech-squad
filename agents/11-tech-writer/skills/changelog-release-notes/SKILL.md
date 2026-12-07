---
name: changelog-release-notes
description: Mantém o CHANGELOG técnico (Keep a Changelog + SemVer) e escreve release notes voltadas ao usuário. Use a cada release ou entrega com mudança visível.
---

# Changelog & Release Notes

## CHANGELOG.md (técnico)
```markdown
## [Unreleased]
### Added
- Login com Google (EPIC-3-T07)
### Changed
### Deprecated
### Removed
### Fixed
- Cupom expirado era aceito no checkout (BUG-41)
### Security
- Atualizada lib X para corrigir CVE-2026-XXXX

## [1.4.0] - 2026-12-06
```
- Fonte: commits (Conventional Commits), PRs e entregas do board.
- Sugira a versão SemVer: breaking → MAJOR; feature → MINOR; fix → PATCH. SRE/PM confirmam.

## Release notes (usuário)
- Linguagem do usuário, não do código: "Agora você pode entrar com sua conta Google" e não "feat(auth): OAuth".
- Ordem: novidades → melhorias → correções → avisos (o que muda para quem já usa).
- Breaking changes com instrução de migração.
- Sem IDs internos, nomes de agentes ou detalhes de infraestrutura.

Saída: `CHANGELOG.md` atualizado + `docs/user/releases/<versao>.md`.
