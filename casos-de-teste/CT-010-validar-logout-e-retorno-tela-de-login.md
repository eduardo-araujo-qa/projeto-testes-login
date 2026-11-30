# CT-010 — Validar logout e retorno à tela de login

## 1. Identificação

- **ID:** CT-010
- **Título:** Validar logout e retorno à tela de login
- **Módulo:** Autenticação
- **Tipo de teste:** Funcional
- **Abordagem:** Teste manual
- **Plataformas:** Android e iOS
- **Origem:** Exercício prático de estudo de QA
- **Status final:** EXECUTADO — PASS APÓS RETESTE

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
- **Plataformas:** Android e iOS.

*Dados fictícios utilizados exclusivamente para o exercício.*

## 5. Cenários de teste

### CT-010.1 — Validar encerramento da sessão e bloqueio pelo botão voltar

**Passos para execução:**

1. Abrir o aplicativo.
2. Realizar login com credenciais válidas.
3. Acessar a área principal do aplicativo.
4. Localizar e selecionar a opção Sair (Logout).
5. Verificar se o aplicativo retorna à tela de login.
6. Pressionar o botão voltar do dispositivo.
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

## 6. Resultado geral

Os três cenários foram avaliados. O CT-010.1 apresentou uma falha na execução inicial, que foi registrada no bug report BR-003. Após a correção simulada, o reteste foi aprovado.

**Resumo da execução:**

| Cenário | Execução inicial | Reteste | Resultado final |
|---|---|---|---|
| CT-010.1 | FAIL | PASS | PASS |
| CT-010.2 | PASS | Não aplicável | PASS |
| CT-010.3 | PASS | Não aplicável | PASS |

**Histórico de execução:**

- Cenários avaliados: 3
- Cenários aprovados inicialmente: 2
- Cenários reprovados inicialmente: 1
- Bugs registrados: 1 (BR-003)
- Bugs encerrados após reteste: 1
- Resultado final: PASS APÓS RETESTE

## 7. Observações finais

- O defeito BR-003 foi identificado durante a execução simulada do CT-010.1.
- O resultado inicial FAIL foi preservado para manter a rastreabilidade.
- A correção e o reteste foram simulados para fins de aprendizado.
- O reteste apresentou resultado PASS, permitindo o encerramento simulado do bug BR-003.

**Nota:** Este documento faz parte de um exercício prático de estudo de QA. Os resultados apresentados não representam testes executados em um aplicativo real.
