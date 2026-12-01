# CT-008 — Validar login após a reconexão com a internet

## 1. Identificação

- **ID:** CT-008
- **Título:** Validar login após a reconexão com a internet
- **Módulo:** Autenticação
- **Tipo de teste:** Funcional
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA
- **Status final:** APROVADO (PASS após reteste)

## 2. Objetivo

Verificar se o sistema permite uma nova tentativa de autenticação após o restabelecimento da conexão com a internet, sem exigir que o usuário reinicie o aplicativo.

## 3. Pré-condições

- O aplicativo deve estar aberto na tela de login.
- Deve existir um usuário previamente cadastrado.
- O usuário deve possuir credenciais válidas.
- O dispositivo deve estar sem conexão à internet.

## 4. Dados de teste

- **E-mail:** eduardo.teste@email.com
- **Senha:** Senha@123

*Dados fictícios utilizados exclusivamente para o exercício.*

## 5. Passos para execução

1. Acessar a tela de login do aplicativo.
2. Informar um e-mail válido.
3. Informar a senha correspondente.
4. Desabilitar a conexão com a internet.
5. Clicar no botão de login.
6. Verificar se o sistema apresenta a mensagem: "Não foi possível conectar. Verifique sua conexão com a internet e tente novamente."
7. Habilitar novamente a conexão com a internet.
8. Fechar a mensagem de erro exibida pelo sistema.
9. Clicar novamente no botão de login.
10. Verificar se o sistema permite realizar uma nova tentativa de autenticação.
11. Verificar se o usuário é autenticado corretamente.
12. Verificar se o aplicativo direciona o usuário para a área principal.

## 6. Resultado esperado

Após o restabelecimento da conexão com a internet:

1. O sistema deve permitir uma nova tentativa de autenticação.
2. O usuário deve conseguir realizar o login com as credenciais válidas.
3. O aplicativo deve direcionar o usuário para a área principal, sem exigir que seja reiniciado.

## 7. Resultado obtido

Durante a execução inicial, após o restabelecimento da conexão com a internet, o sistema não permitiu uma nova tentativa de autenticação.

O botão de login permaneceu desabilitado e o indicador de carregamento continuou sendo exibido. Para conseguir realizar o login, o usuário precisou fechar e abrir novamente o aplicativo.

## 8. Resultado da execução

**Status: REPROVADO (FAIL)**

O comportamento apresentado não correspondeu ao resultado esperado, pois o aplicativo não permitiu uma nova tentativa de autenticação após o restabelecimento da conexão, exigindo que o usuário reiniciasse o aplicativo.

**Bug relacionado:** BR-002.

## 9. Reteste após correção

**Resultado do reteste: APROVADO (PASS)**

**Resultado obtido no reteste:**

Após o restabelecimento da conexão com a internet e o fechamento da mensagem de erro, o botão de login voltou a ficar habilitado, permitindo uma nova tentativa de autenticação.

O indicador de carregamento desapareceu e o usuário foi direcionado para a área principal do aplicativo, sem exigir que o aplicativo fosse reiniciado.

O comportamento apresentado correspondeu ao resultado esperado, validando a correção simulada do defeito registrado no BR-002.

## 10. Conclusão

O caso de teste foi reprovado na execução inicial devido à impossibilidade de realizar uma nova tentativa de autenticação após o restabelecimento da conexão com a internet.

Após a correção simulada, o reteste foi aprovado, confirmando que o aplicativo voltou a permitir a autenticação sem exigir que fosse reiniciado.

**Histórico de execução:**

- Execução inicial: FAIL
- Bug relacionado: BR-002
- Reteste após correção: PASS
- Resultado final: APROVADO (PASS após reteste)
