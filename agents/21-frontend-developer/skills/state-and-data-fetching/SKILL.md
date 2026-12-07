---
name: state-and-data-fetching
description: Implementa busca de dados, cache, mutações, formulários e estado de UI de forma previsível, com todos os estados (carregando, vazio, erro, sucesso). Use ao integrar telas com a API ou gerenciar estado compartilhado.
---

# State & Data Fetching

## Classifique o estado
| Tipo | Onde vive | Ferramenta default |
|---|---|---|
| Dados do servidor | Cache de queries | TanStack Query / SWR / loaders do framework |
| Estado de URL (filtros, página, aba) | Query string / rota | Router |
| Formulário | Biblioteca de form | React Hook Form + schema (zod) |
| UI local (modal aberto) | Componente | `useState` |
| Global de cliente (tema, sessão) | Store mínima | Context / Zustand |

Não duplique dados do servidor em store global.

## Integração com API
- Cliente tipado gerado do OpenAPI (ou tipos derivados do contrato).
- Mocks do contrato (MSW) para desenvolvimento e testes enquanto o backend não existe.
- Tratamento centralizado: 401 → fluxo de reautenticação; 403 → tela sem permissão; 422 → erros nos campos; 5xx/rede → mensagem de erro com opção de tentar novamente.
- Mutações: desabilitar envio duplicado; atualização otimista só quando reversível; invalidar queries afetadas.
- Cancelar requisições obsoletas (troca rápida de filtros).

## Checklist por tela
- [ ] Carregando (skeleton/spinner conforme spec)
- [ ] Vazio
- [ ] Erro com ação de recuperação
- [ ] Sucesso
- [ ] Sem permissão / sessão expirada
- [ ] Formulário: validação de cliente espelha a do servidor, mas o erro do servidor é exibido
