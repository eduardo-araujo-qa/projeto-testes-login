# CT-010 — Validar logout e retorno à tela de login

## 1. Identificação

- **ID:** CT-010
- **Título:** Validar logout e retorno à tela de login
- **Módulo:** Autenticação
- **Tipo de teste:** Funcional
- **Abordagem:** Teste manual
- **Plataformas:** Android (cobertura documentada).
- **Origem:** Exercício prático de estudo de QA
- **Status final:** APROVADO (PASS após reteste)

## 2. Objetivo

Verificar se o sistema encerra corretamente a sessão do usuário após a utilização da opção Sair (Logout), redirecionando-o para a tela de login e impedindo o acesso à área autenticada sem uma nova autenticação.

## 3. Pré-condições

- O aplicativo deve estar instalado no dispositivo.
- Deve existir um usuário previamente cadastrado.
- O usuário deve possuir credenciais válidas.
- O usuário deve estar autenticado e na área principal do aplicativo.
- O dispositivo deve possuir conexão com a internet.

## 4. Dados de teste

- **E-mail:** eduardo.teste@email.com
- **Senha:** Senha@123
- **Ação:** Sair (Logout)
- **Plataforma considerada nos cenários documentados:** Android.

*Dados fictícios utilizados exclusivamente para o exercício.*

## 5. Cenários de teste

### CT-010.1 — Validar encerramento da sessão e bloqueio pelo botão voltar

**Passos para execução:**

1. Abrir o aplicativo.
2. Realizar login com credenciais válidas.
3. Acessar a área principal do aplicativo.
4. Localizar e selecionar a opção Sair (Logout).
5. Verificar se o aplicativo retorna à tela de login.
6. Pressionar o botão voltar do dispositivo Android.
7. Observar se o usuário consegue retornar à área autenticada.

**Resultado esperado:**

O sistema deve encerrar a sessão do usuário e redirecioná-lo para a tela de login. Ao pressionar o botão voltar do dispositivo, o usuário não deve conseguir acessar novamente a área autenticada sem informar suas credenciais.

**Resultado obtido — Execução inicial:**

Após realizar logout e retornar à tela de login, o usuário pressionou o botão voltar do Android e conseguiu acessar novamente a área principal do aplicativo, sem informar suas credenciais.

**Status inicial:** REPROVADO (FAIL)

**Bug relacionado:** BR-003.

**Reteste após correção simulada:**

Após a correção simulada, o usuário realizou logout e retornou à tela de login. Ao pressionar o botão voltar do Android, permaneceu na tela de login, sem conseguir acessar a área autenticada.

**Status do reteste:** APROVADO (PASS)

**Status final do cenário:** PASS APÓS RETESTE.

**Observação sobre a plataforma:**

Este cenário foi elaborado considerando o comportamento do botão voltar do sistema operacional Android. A execução simulada e o reteste documentados referem-se exclusivamente a essa plataforma. O comportamento equivalente no iOS não foi validado neste cenário.

### CT-010.2 — Validar encerramento da sessão após fechar e abrir novamente o aplicativo

**Passos para execução:**

1. Abrir o aplicativo.
2. Realizar login com credenciais válidas.
3. Acessar a área principal do aplicativo.
4. Selecionar a opção Sair (Logout).
5. Confirmar que o aplicativo retornou à tela de login.
6. Fechar completamente o aplicativo.
7. Abrir novamente o aplicativo.
8. Observar qual tela é apresentada.

**Resultado esperado:**

O sistema deve manter a sessão encerrada após o fechamento e a reabertura do aplicativo. O usuário deve visualizar a tela de login e precisar informar novamente suas credenciais para acessar a área principal.

**Resultado obtido:**

Após realizar logout, fechar completamente e abrir novamente o aplicativo, o sistema apresentou a tela de login. O usuário precisaria informar novamente suas credenciais para acessar a área principal.

**Status:** APROVADO (PASS)

**Observação:** Resultado baseado em cenário simulado.

### CT-010.3 — Validar os campos da tela de login após logout

**Passos para execução:**

1. Abrir o aplicativo.
2. Realizar login com credenciais válidas.
3. Acessar a área principal do aplicativo.
4. Selecionar a opção Sair (Logout).
5. Verificar os campos apresentados na tela de login.
6. Observar se o campo de e-mail permanece preenchido.
7. Verificar se o campo de senha está vazio.

**Resultado esperado:**

Após o logout, o sistema deve apresentar a tela de login. O campo de e-mail poderá permanecer preenchido, mas o campo de senha deverá estar vazio. O usuário deverá informar novamente sua senha para realizar uma nova autenticação.

**Resultado obtido:**

Após realizar logout, o aplicativo retornou à tela de login, mantendo o endereço de e-mail preenchido e apresentando o campo de senha vazio.

**Status:** APROVADO (PASS)

**Observação:** Resultado baseado em cenário simulado.

## 7. Resultado obtido

Os três cenários apresentaram os seguintes resultados:

- **CT-010.1:** Na execução inicial, o usuário conseguiu retornar à área autenticada após o logout utilizando o botão voltar do Android. Após a correção simulada, o reteste confirmou que o acesso permaneceu bloqueado.
- **CT-010.2:** Após fechar e abrir novamente o aplicativo, o sistema apresentou a tela de login, mantendo a sessão encerrada.
- **CT-010.3:** Após o logout, o campo de e-mail permaneceu preenchido e o campo de senha ficou vazio.

## 8. Resultado da execução

**Status: APROVADO (PASS após reteste)**

Dois cenários foram aprovados na execução inicial. O cenário CT-010.1 apresentou FAIL inicialmente, sendo posteriormente aprovado após a correção simulada.

**Resumo da execução:**

| Cenário | Execução inicial | Reteste | Resultado final |
|---|---|---|---|
| CT-010.1 | FAIL | PASS | PASS |
| CT-010.2 | PASS | Não aplicável | PASS |
| CT-010.3 | PASS | Não aplicável | PASS |

- Cenários avaliados: 3
- Cenários aprovados inicialmente: 2
- Cenários reprovados inicialmente: 1
- Bugs registrados: 1 (BR-003)

## 9. Reteste após correção

**Cenário retestado:** CT-010.1

**Bug relacionado:** BR-003.

**Resultado do reteste: APROVADO (PASS)**

Após a correção simulada, o usuário realizou logout e retornou à tela de login. Ao pressionar o botão voltar do Android, permaneceu na tela de login, sem conseguir acessar a área autenticada.

O comportamento apresentado correspondeu ao resultado esperado, confirmando que o acesso à área autenticada foi bloqueado após o encerramento da sessão.

## 10. Conclusão

O caso de teste foi aprovado após a correção simulada do defeito identificado no cenário CT-010.1.

Os cenários CT-010.2 e CT-010.3 foram aprovados na execução inicial, confirmando que o aplicativo mantém a sessão encerrada após ser fechado e reaberto e apresenta corretamente os campos de e-mail e senha após o logout.

O reteste do CT-010.1 também foi aprovado, confirmando que o usuário não consegue retornar à área autenticada utilizando o botão voltar do Android após realizar logout.

**Limitação de cobertura de plataforma:**

A cobertura documentada deste caso de teste considera o Android. Embora o projeto tenha como objetivo contemplar aplicativos Android e iOS, não há resultados de execução específicos do iOS registrados neste documento. Portanto, a validação no iOS permanece pendente.

**Histórico de execução:**

- Cenários avaliados: 3
- Execução inicial: 2 PASS e 1 FAIL
- Bug relacionado: BR-003
- Reteste após correção: PASS
- Resultado final: APROVADO (PASS após reteste)

**Observação:** Este documento faz parte de um exercício prático de estudo de QA. Os resultados apresentados não representam testes executados em um aplicativo real.
