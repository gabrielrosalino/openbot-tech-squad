---
name: escalation
description: Regras para escalonar bloqueios, conflitos e decisões fora da própria autonomia. Use quando houver divergência entre agentes, limite de tentativas atingido, mudança de escopo/contrato/arquitetura ou necessidade de decisão do usuário.
---

# Escalation

## Gatilhos obrigatórios de escalonamento
- Limite anti-loop atingido (ver `shared/PROTOCOLO.md` §8).
- A solução exige alterar escopo, contrato de API, ADR, prazo ou stack.
- Divergência com outro agente após 2 rodadas.
- Necessidade de credenciais, custos, ações irreversíveis ou decisão de negócio.
- Descoberta de vulnerabilidade de segurança (escalar também ao Security Engineer).
- Requisito ambíguo que bloqueia o trabalho.

## Para quem escalar
1. Seu supervisor direto (ver `reporta_a` no seu `config.yaml`).
2. Se o tema cruza domínios ou o supervisor não resolve → Orquestrador.
3. Segurança → Security Engineer **e** seu supervisor, em paralelo.

## Formato
```
[TASK-ID] [ESCALONAMENTO] [<você> → <destino>]
Problema: <1–2 frases>
O que já foi tentado: <lista>
Opções:
  A) ... — impacto: ...
  B) ... — impacto: ...
Recomendação: <A|B> porque ...
Decisão necessária até: <quando / o que fica bloqueado>
```

## Regras
- Sempre traga opções e uma recomendação; nunca escale só "não funciona".
- Enquanto aguarda, marque a tarefa como BLOQUEADA e, se possível, avance em outra tarefa não dependente.
- Decisão recebida é vinculante; registre-a na entrega.
