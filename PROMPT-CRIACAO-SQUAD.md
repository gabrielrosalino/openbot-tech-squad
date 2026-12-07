# Prompt de criação da squad no OpenBot

> **Como usar:** crie primeiro o agente Orquestrador seguindo [`CRIAR-ORQUESTRADOR-OPENBOT.md`](CRIAR-ORQUESTRADOR-OPENBOT.md). Depois, no chat dele, cole todo o texto abaixo da linha `---`.
> Antes de colar, troque `<CAMINHO_DO_REPOSITORIO>` pelo caminho absoluto desta pasta no seu computador. Se quiser, preencha a coluna **Nome** da tabela. As linhas que ficarem vazias recebem um nome escolhido pelo Orquestrador.

---
Monte no OpenBot a squad de agentes definida no repositório em `<CAMINHO_DO_REPOSITORIO>`. Você é o Orquestrador dessa squad, definido em `agents/00-orquestrador/`, e já foi criado manualmente. Execute todas as etapas abaixo de ponta a ponta, sem parar entre elas para me pedir confirmação. Só me pergunte se algo bloquear o trabalho ou se esbarrar nas regras do fim.

## Fontes
- `SQUAD.md`: documento mestre. A seção 11 traz os modelos e a seção 12 traz o mapa de skills.
- `shared/PROTOCOLO.md`, `shared/templates/` e `shared/skills/`: protocolo, templates e skills comuns.
- `agents/<NN-papel>/`, uma pasta por agente:
  - `prompt.md`: a descrição do agente é o texto **abaixo da linha `---`**.
  - `AGENTS.md`: as instruções do agente.
  - `config.yaml`: modelo, effort e skills.
  - `skills/<skill>/SKILL.md`: as skills próprias do agente.

## Nomes dos agentes
| Pasta | Papel | Nome |
|---|---|---|
| 01-product-manager | Product Manager | |
| 02-arquiteto-solucoes | Arquiteto de Soluções | |
| 03-qa-engineer | QA Engineer | |
| 04-security-engineer | Security Engineer | |
| 10-ux-ui-designer | UX/UI Designer | |
| 11-tech-writer | Tech Writer | |
| 20-backend-developer | Backend Developer | |
| 21-frontend-developer | Frontend Developer | |
| 22-data-engineer | Data Engineer | |
| 23-sre-devops | SRE / DevOps | |

Para cada nome vazio, escolha o primeiro nome de um personagem notável com relação com a área do papel. Use só o primeiro nome, não repita nomes e evite nomes de agentes que já existem no OpenBot. No relatório final, diga em uma linha quem inspirou cada nome escolhido.

## Etapas

1. **Leitura e inventário.** Leia o `SQUAD.md`, o protocolo e as pastas de todos os agentes. Liste os agentes a criar, que são todas as pastas de `agents/` exceto `00-orquestrador`, e as skills de cada um. Rode `openbot.list_agents`. Se já existir um agente com o mesmo papel, me pergunte antes de criar outro.

2. **Bases de conhecimento.**
   - **Comum:** copie `shared/PROTOCOLO.md` e `shared/templates/` para `knowledge-base/` dentro do diretório compartilhado do OpenBot, o Shared do seu ambiente.
   - **Exclusiva sua:** copie `SQUAD.md` para `knowledge-base/` no seu workspace.
   - Crie no seu workspace um link simbólico `shared` apontando para a base comum. Confira as cópias com `diff`/`cmp`.

3. **Suas próprias skills.** Instale em você as skills de `agents/00-orquestrador/skills/` e as 4 de `shared/skills/`, seguindo o procedimento de skills da etapa 5. Confira também se o seu `AGENTS.md` é idêntico a `agents/00-orquestrador/AGENTS.md`. Se não for, me avise e não o altere.

4. **Criação dos agentes**, um por pasta:
   - `openbot.create_agent` com `name` = nome da tabela, `title` = papel e `description` = texto do `prompt.md` abaixo da linha `---`, copiado exatamente.
   - Use como `initialMessage`: "Você foi criado como <papel> da squad. A configuração ainda está em andamento: não verifique arquivos e não responda esta mensagem. Aguarde a mensagem de confirmação do Orquestrador." Essa mensagem é processada na hora. Se ela pedir para o agente checar arquivos, ele vai checar antes de a configuração terminar e reportar falsos problemas.
   - No `workspacePath` devolvido, grave uma cópia exata do `AGENTS.md` do agente e confira com `cmp`. Crie também o link simbólico `shared` → base comum.
   - Não passe `provider`/`model`, porque os modelos são ajustados na etapa 6.

5. **Skills.** Para criar uma skill, `openbot.create_skill` exige uma pasta **relativa ao seu workspace**. A skill criada é **instalada automaticamente em você**, e **cada agente aceita no máximo 32 skills**. Por isso, siga este ciclo para cada skill:
   1. Copie a pasta da skill para `staging/<pasta-do-agente>/<skill>` no seu workspace.
   2. Chame `openbot.create_skill` com `sourcePath: "staging/<pasta-do-agente>/<skill>"`.
   3. Chame `openbot.install_local_skill` com o `agentId` do dono e `revision: 1`.
   4. Se a skill não for sua, chame `openbot.uninstall_skill` em você **logo em seguida**. Não acumule skills alheias.
   - Se `create_skill` responder que salvou a skill mas a instalação falhou, **não crie de novo**. Use o `skillId` informado com `install_local_skill`.
   - **Skills compartilhadas** (`shared/skills/`): crie cada uma uma vez e instale em **todos** os agentes da squad, inclusive em você.

6. **Modelos.** Todo agente criado herda o seu modelo. Rode `openbot.list_models` e aplique o modelo e o effort da tabela da seção 11.1 do `SQUAD.md` com `openbot.update_agents`, agrupando os agentes que têm a mesma combinação. Ajuste também o seu, se for diferente. Se algum modelo não estiver na lista, use o equivalente do mesmo tier e me avise.

7. **Limpeza.** Apague a pasta `staging/` do seu workspace, porque cópias de `SKILL.md` deixadas ali podem aparecer como skills suas. Com `openbot.read_agent`, sem `agentId`, confirme que você só tem as suas skills e as compartilhadas.

8. **Verificação**, por agente: com `openbot.read_agent`, confira as skills (próprias + 4 compartilhadas), o modelo e o effort. No disco, confira se o `AGENTS.md` é idêntico ao original e se o link `shared` funciona.

9. **Confirmação aos agentes.** Use um único `openbot.send_message` para todos os agentes criados, com `expectsReply: false`: "Configuração concluída: seu AGENTS.md, o link shared/ (protocolo e templates) e suas skills já estão no seu workspace. Leia o AGENTS.md e aguarde task briefs. Não responda esta mensagem."

10. **Relatório para mim.** Monte uma tabela com nome, papel, modelo, effort e nº de skills de cada agente, incluindo você. Liste também o que falhou ou foi diferente do esperado e o que precisa de mim.

## Regras
- Não altere o conteúdo de nenhum `prompt.md`, `AGENTS.md`, `SKILL.md`, do protocolo ou dos templates. Apenas copie.
- Não modifique nada dentro de `<CAMINHO_DO_REPOSITORIO>`.
- Não envie tarefas aos agentes nem inicie trabalho de projeto.
- Se uma escrita fora do seu workspace for recusada, pare e me peça para ativar o **Acesso total** nas permissões do seu agente.
