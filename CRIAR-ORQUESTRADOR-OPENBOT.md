# Como criar o agente Orquestrador manualmente no OpenBot

O Orquestrador é o único agente criado à mão. Depois de configurado, ele mesmo cria o resto da squad a partir do [`PROMPT-CRIACAO-SQUAD.md`](PROMPT-CRIACAO-SQUAD.md).

## Pré-requisitos
- OpenBot instalado e aberto no computador onde a squad vai rodar.
- Provedor **Claude** conectado ao OpenBot, porque os modelos recomendados no `SQUAD.md` são Claude Opus 5.5, Sonnet 5.5 e Haiku 5.5.
- Esta pasta (`SQUAD.md`, `agents/`, `shared/`) copiada para esse computador. Anote o caminho absoluto dela.

## Passo 1 — Criar o agente
Crie um novo agente pela barra lateral do OpenBot e preencha:

| Campo | Valor |
|---|---|
| Nome | O primeiro nome que você quiser |
| Título | `Orquestrador` |
| Descrição | Todo o texto de `agents/00-orquestrador/prompt.md` **abaixo da linha `---`**. Ele tem menos de 2.000 caracteres, o limite do campo. |

> Não cole a linha de título nem a nota do topo do `prompt.md`. Copie só o que vem depois da linha `---`.

Se o OpenBot mostrar uma pergunta de boas-vindas logo depois da criação, você pode ignorá-la.

## Passo 2 — Modelo
Abra as **configurações do agente** no painel lateral do chat dele e, em **Modelo do agente** (*Agent model*), escolha:
- Provedor: **Claude**
- Modelo: **Claude Opus 5.5** (`claude-opus-5-5`)
- Effort (esforço de raciocínio): **high**

## Passo 3 — Permissões
Ainda nas configurações do agente, em **Permissões → Acesso** (*Permissions → Access*), escolha **Acesso total** (*Full access*).

Isso é necessário porque o Orquestrador vai:
- ler os arquivos desta pasta;
- gravar o `AGENTS.md` e o link `shared` no workspace de cada agente que criar;
- criar a base de conhecimento comum no diretório compartilhado do OpenBot.

Com **Somente workspace** (*Workspace only*), essas escritas são recusadas. Só você pode ativar o Acesso total; o agente não consegue ativá-lo sozinho.

## Passo 4 — Instruções
Nas configurações do agente, abra **Instruções** (*Instructions*). Elas ficam gravadas no arquivo `AGENTS.md` do workspace do agente.

1. **Apague todo o conteúdo** que estiver lá.
2. Cole o conteúdo **completo** de `agents/00-orquestrador/AGENTS.md`.
3. Salve.

> Cuidado: não cole o `prompt.md` nas Instruções, e não cole nada no meio de um texto que já esteja lá. Um texto colado no meio de uma linha quebra a tabela de identidade do arquivo. O Orquestrador confere se as Instruções são idênticas ao `AGENTS.md` original e avisa se houver diferença.

## Passo 5 — Enviar o prompt de criação da squad
1. Abra `PROMPT-CRIACAO-SQUAD.md`.
2. Troque `<CAMINHO_DO_REPOSITORIO>` pelo caminho absoluto desta pasta.
3. Se quiser, preencha a coluna **Nome** da tabela. Os nomes vazios são escolhidos pelo Orquestrador.
4. Copie todo o texto abaixo da linha `---` e envie no chat do Orquestrador.

O processo cria 10 agentes e cerca de 40 skills e leva alguns minutos. No final, o Orquestrador mostra uma tabela com cada agente, o modelo, o effort e o número de skills, além de tudo que falhou ou precisa de você.

## Conferência rápida depois da criação
- Cada agente aparece na barra lateral com o nome e o título definidos.
- Nas configurações de cada agente, **Modelo do agente** segue a seção 11.1 do `SQUAD.md`.
- O Orquestrador tem só as skills dele (`workflow-routing`, `task-decomposition`, `quality-gates`, `status-reporting`) mais as 4 compartilhadas (`handoff-protocol`, `escalation`, `git-workflow`, `definition-of-done`).

## Problemas comuns
| Sintoma | Causa | O que fazer |
|---|---|---|
| Logo após a criação, um agente diz que o `AGENTS.md` ou as skills não existem | Ele conferiu antes de a configuração terminar | Nada. O Orquestrador manda uma confirmação no final; se precisar, peça a ele para reenviar. |
| O Orquestrador diz que uma escrita foi recusada | O acesso dele está em **Somente workspace** | Ative o **Acesso total** (passo 3) e peça para ele continuar. |
| O Orquestrador aparece com skills de outros agentes | Sobraram skills que ele instalou em si mesmo ao criá-las | Peça para ele desinstalar de si as skills que não são dele e apagar a pasta `staging/`. |
| Todos os agentes estão no mesmo modelo | Agente criado herda o modelo de quem o criou | Peça ao Orquestrador para aplicar a seção 11.1 do `SQUAD.md` (etapa 6 do prompt). |
