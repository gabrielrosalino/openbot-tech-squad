---
name: infrastructure-as-code
description: Provisiona e altera infraestrutura exclusivamente via código (Terraform/OpenTofu, Pulumi, CDK ou equivalente), com plan revisado, estado remoto e ambientes isolados. Use para qualquer recurso de infraestrutura.
---

# Infrastructure as Code

## Regras
1. Nenhum recurso criado manualmente no console. Exceção: mitigação de incidente → convertida em código em até 1 entrega.
2. Estado remoto com lock e criptografia; nunca commitado.
3. Ambientes isolados (workspaces/diretórios/contas separadas): `staging` espelha `produção` em menor escala.
4. Módulos reutilizáveis; variáveis por ambiente; sem valores sensíveis em `.tfvars` versionados.
5. Todo `apply` precedido de `plan` revisado e anexado ao PR.
6. Recursos com tags: `projeto`, `ambiente`, `dono`, `custo`.
7. Segurança por padrão: buckets privados, criptografia em repouso, security groups mínimos, sem portas de admin abertas à internet, IAM com menor privilégio.
8. IaC scanning (tfsec/checkov/trivy config) no pipeline.

## Fluxo
```
PR com mudança → plan automático no CI → revisão (SRE + Security se rede/IAM) → merge
→ apply em staging → verificação → apply em produção (confirmação do usuário se destrutivo, custo novo ou 1º deploy)
```

## Checklist de plan
- [ ] Algum recurso será **destruído/recriado**? (atenção a bancos e volumes) → exige aprovação explícita.
- [ ] Custo mensal estimado da mudança (infracost ou estimativa) informado ao Orquestrador.
- [ ] Backups/snapshots antes de mudanças em dados.
