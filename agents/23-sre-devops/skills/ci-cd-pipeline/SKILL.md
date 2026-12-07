---
name: ci-cd-pipeline
description: Cria e mantém pipelines de CI/CD rápidos e confiáveis com estágios de qualidade, segurança e deploy por ambiente. Use no início do projeto e sempre que o processo de build, teste ou entrega mudar.
---

# CI/CD Pipeline

## Estágios padrão
```mermaid
flowchart LR
  A[Push/PR] --> B[Install + cache]
  B --> C[Lint + format + type-check]
  B --> D[Testes unit]
  B --> E[Secret scan + SCA + SAST]
  C & D & E --> F[Build artefato/imagem]
  F --> G[Testes integração]
  G --> H[Deploy preview/staging]
  H --> I[E2E do QA + smoke]
  I --> J{G4 aprovado + merge em main}
  J --> K[Deploy produção<br/>estratégia segura]
  K --> L[Verificação pós-deploy<br/>rollback automático se falhar]
```

## Regras
- PR: estágios até "Testes integração" (e preview quando houver UI) são obrigatórios para merge.
- Artefato construído **uma vez** e promovido entre ambientes (mesma imagem, config diferente).
- Imagens com tag imutável (SHA do commit); nunca `latest` em produção.
- Cache de dependências; jobs paralelos; meta: feedback de PR < 10 min.
- Segredos via secrets do CI/OIDC para o provedor (sem chaves de longa duração).
- Permissões do pipeline com escopo mínimo (`permissions:` explícito no GitHub Actions).
- Ações/imagens de terceiros fixadas por versão/SHA.
- Teste instável no CI → BUG para o dono; nunca `continue-on-error` silencioso.

## Saída
Workflows versionados + `docs/runbooks/pipeline.md` (estágios, como rodar localmente, como depurar falhas).
