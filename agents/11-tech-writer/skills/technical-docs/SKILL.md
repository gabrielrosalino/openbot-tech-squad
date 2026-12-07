---
name: technical-docs
description: Escreve e atualiza README, guias de instalação, desenvolvimento e contribuição, e documentação de arquitetura para humanos. Use após mudanças que afetam como o projeto é instalado, executado, testado ou entendido.
---

# Technical Docs

## README.md — estrutura padrão
```markdown
# <Nome>
<Uma frase: o que é e para quem.>

## Funcionalidades
## Requisitos (versões)
## Começando
1. Clonar
2. Configurar ambiente (`cp .env.example .env` e o que preencher)
3. Instalar dependências
4. Rodar (`<comando>`) → acessar <url local>
## Testes (`<comando>`)
## Estrutura do projeto (árvore curta com 1 linha por pasta)
## Deploy (link para runbook)
## Documentação adicional (links)
## Licença
```

## Procedimento
1. Leia o diff/entrega, ADRs e configs (`package.json`, `Makefile`, `docker-compose`, `.env.example`).
2. Atualize somente o que mudou; remova o que ficou obsoleto.
3. **Valide**: execute os passos de "Começando" em ambiente limpo quando possível; registre o resultado na entrega.
4. Pergunte ao dono (canal lateral) o que não estiver claro nos artefatos — não invente.

## Estilo
- Imperativo nos passos ("Execute", "Copie").
- Blocos de código com linguagem e comandos copiáveis (sem `$` no início).
- Uma ideia por parágrafo; listas para sequências.
- Links relativos para outros docs do repositório.
