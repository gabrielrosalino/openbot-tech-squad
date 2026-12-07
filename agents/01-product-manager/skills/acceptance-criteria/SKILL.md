---
name: acceptance-criteria
description: Escreve critérios de aceite testáveis em Gherkin (Dado/Quando/Então), cobrindo caminho feliz, erros e bordas. Use ao escrever ou revisar qualquer user story ou task brief.
---

# Acceptance Criteria (Gherkin)

## Regras
1. Cada cenário testa **um** comportamento observável.
2. "Então" descreve resultado verificável externamente (tela, resposta HTTP, registro, e-mail) — nunca estado interno.
3. Valores concretos em vez de adjetivos: "em até 2 s", "mensagem 'E-mail inválido'", "status 422".
4. Cubra no mínimo: caminho feliz · validação/erro · borda (vazio, limite, duplicado) · permissão (quem NÃO pode).
5. Sem detalhes de implementação ("clicar no botão com id #btn-x" → "aciona 'Entrar'").

## Exemplo
```gherkin
Funcionalidade: Login por e-mail

  Cenário: Login com credenciais válidas
    Dado um usuário cadastrado com e-mail "ana@exemplo.com" e senha válida
    Quando ele envia e-mail e senha corretos
    Então ele é redirecionado para o painel
    E uma sessão válida por 7 dias é criada

  Cenário: Senha incorreta
    Dado um usuário cadastrado
    Quando ele envia a senha incorreta
    Então vê a mensagem "E-mail ou senha incorretos"
    E a mensagem não revela qual dos dois campos está errado

  Cenário: Bloqueio após tentativas
    Dado que houve 5 tentativas falhas em 15 minutos
    Quando uma 6ª tentativa é feita
    Então o login é recusado por 15 minutos
```

## Checklist de revisão
- [ ] QA consegue automatizar sem perguntar nada?
- [ ] Existe pelo menos um cenário negativo?
- [ ] Não há termos vagos (rápido, fácil, intuitivo, adequado)?
- [ ] Critérios de segurança/privacidade presentes quando há dados sensíveis?
