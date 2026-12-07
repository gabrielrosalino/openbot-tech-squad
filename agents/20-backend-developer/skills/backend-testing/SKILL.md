---
name: backend-testing
description: Escreve testes unitários e de integração de backend rápidos, determinísticos e significativos. Use ao implementar qualquer lógica de backend e ao corrigir bugs.
---

# Backend Testing

## O que testar onde
| Nível | Alvo | Dependências |
|---|---|---|
| Unit | Regras de negócio, validações, cálculos, mapeamentos | Tudo externo mockado/fake |
| Integração | Repositórios, endpoints HTTP, filas | Banco real em contêiner (Testcontainers/docker compose), serviços externos mockados no limite |

## Regras
- Cada critério de aceite do backend tem ao menos um teste correspondente.
- Bug corrigido = teste que falhava antes e passa depois.
- Determinismo: sem dependência de hora atual (injete relógio), aleatoriedade (seed) ou ordem de execução.
- Dados de teste via factories/builders; nada de dados pessoais reais.
- Teste comportamento observável (retorno, efeito persistido, chamada a gateway), não detalhes internos.
- Nomeie pelo comportamento: `rejeita pedido quando estoque é insuficiente`.
- Cubra: feliz · validação · autorização negada · não encontrado · conflito/concorrência · falha de dependência externa (timeout).

## Meta
- Cobertura ≥ 80% de linhas no código novo (meta da squad; o Arquiteto pode ajustar).
- Suíte unitária < 1 min localmente; integração isolada e paralelizável.

## Antes de entregar
Execute a suíte completa (não só os testes novos) e cite comando + resultado na entrega.
