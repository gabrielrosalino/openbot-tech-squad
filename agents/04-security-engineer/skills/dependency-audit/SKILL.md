---
name: dependency-audit
description: Audita dependências de terceiros quanto a vulnerabilidades conhecidas (CVE), licenças, manutenção e risco de supply chain. Use ao adicionar dependência nova, antes de releases e periodicamente.
---

# Dependency Audit

## Procedimento
1. **SCA**: execute o scanner da stack (`npm audit`/`pnpm audit`, `pip-audit`, `govulncheck`, `cargo audit`, OSV-Scanner, Trivy).
2. **Triagem** de cada achado:
   - A função vulnerável é alcançável no nosso uso? (reachability)
   - Há versão corrigida? Upgrade é breaking?
   - Severidade ajustada ao contexto.
3. **Nova dependência** — checar antes de aprovar:
   - [ ] Mantida (release/commit recente, issues respondidas).
   - [ ] Popularidade compatível; nome correto (evitar typosquatting).
   - [ ] Licença compatível (MIT/Apache/BSD ok; GPL/AGPL → avisar Arquiteto e Orquestrador).
   - [ ] Sem scripts de instalação suspeitos.
   - [ ] Realmente necessária (não reimplementa 5 linhas).
4. **Lockfile** sempre versionado; versões fixadas.
5. **Automação**: com o SRE, habilitar scan no CI e atualização automática de dependências (Dependabot/Renovate) com PRs revisados.

## Saída
`docs/security/deps-<data>.md`:
```markdown
| Pacote | Versão | CVE | Severidade (contexto) | Alcançável? | Ação | Dono |
```
Críticas/Altas alcançáveis → bloqueio + task para o dono do código.
