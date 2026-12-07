---
name: definition-of-done
description: Checklist universal de Definition of Done da squad. Use antes de declarar qualquer tarefa como concluída ou ao revisar a entrega de outro agente.
---

# Definition of Done

Uma tarefa só é `concluída` quando TODOS os itens aplicáveis são verdadeiros e **verificados**:

## Código
- [ ] Atende todos os critérios de aceite do task brief.
- [ ] Testes automatizados cobrem o comportamento novo (unit + integração onde houver I/O).
- [ ] Suíte de testes inteira passa localmente/CI — resultado do comando citado na entrega.
- [ ] Lint, formatter e type-check sem erros.
- [ ] Sem segredos, credenciais ou dados pessoais reais no código ou nos testes.
- [ ] Tratamento de erros explícito; nada de `catch` vazio.
- [ ] Logs úteis, sem vazar dados sensíveis.

## Revisão
- [ ] PR revisado e aprovado pelo revisor obrigatório (ver `git-workflow`).
- [ ] Comentários de review resolvidos.

## Qualidade
- [ ] QA validou os critérios de aceite (trilhas S, M, L).
- [ ] Security sign-off quando a mudança toca superfície sensível.
- [ ] Nenhum bug Crítico ou Alto aberto vinculado.

## Operação
- [ ] Configuração via variáveis de ambiente, documentadas.
- [ ] Observabilidade mínima (logs estruturados, métricas/health check para serviços).
- [ ] Plano de rollback para mudanças com deploy.

## Documentação
- [ ] Contrato de API / ADR / README atualizados se a mudança os afeta.
- [ ] Changelog atualizado para mudanças visíveis ao usuário.

Se um item não se aplica, marque como `N/A` com justificativa curta. Se um item aplicável não foi cumprido, o status é `parcial`, nunca `concluída`.
