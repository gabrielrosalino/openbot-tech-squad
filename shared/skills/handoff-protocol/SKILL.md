---
name: handoff-protocol
description: Protocolo padrão para delegar, receber e devolver tarefas entre agentes da squad. Use sempre que for passar trabalho a outro agente, aceitar uma tarefa ou reportar a conclusão/bloqueio de uma tarefa.
---

# Handoff Protocol

## Quando usar
- Ao delegar uma tarefa (descendo na hierarquia ou para par autorizado).
- Ao receber um task brief (aceitar, pedir esclarecimento ou recusar).
- Ao concluir, entregar parcialmente ou bloquear uma tarefa.

## Procedimento — delegar
1. Confirme que a tarefa atende a Definition of Ready (ver `shared/PROTOCOLO.md` §4).
2. Preencha `shared/templates/task-brief.md` — nunca delegue só com texto livre.
3. Liste **caminhos de arquivos** nas entradas; não cole conteúdo longo na mensagem.
4. Defina critérios de aceite verificáveis e o limite de tentativas.
5. Salve em `.squad/handoffs/<TASK-ID>-<de>-<para>.md` e atualize `.squad/board.md`.

## Procedimento — receber
1. Leia o brief e TODOS os artefatos de entrada antes de começar.
2. Em até 1 resposta, faça uma destas:
   - **Aceitar**: mova a tarefa para EM_ANDAMENTO.
   - **Esclarecer**: liste perguntas objetivas e numeradas (máx. 2 rodadas).
   - **Recusar/redirecionar**: se a tarefa estiver fora da sua atribuição, diga qual agente deveria recebê-la.
3. Nunca inicie trabalho com premissa não confirmada sobre escopo; premissas técnicas menores podem ser assumidas e **registradas** na entrega.

## Procedimento — entregar
1. Execute a verificação antes de declarar concluído (testes, lint, build, checklist).
2. Preencha `shared/templates/entrega.md` com status honesto: `concluída`, `parcial` ou `bloqueada`.
3. Reporte o resultado real dos comandos. Nunca declare "testes passando" sem tê-los executado.
4. Atualize `.squad/board.md`.

## Anti-padrões
- Delegar "resolva o login" sem critérios de aceite.
- Entregar "feito" sem evidência de verificação.
- Repassar a tarefa adiante sem ler o brief (telefone sem fio).
- Esconder dívida técnica ou atalhos tomados.
