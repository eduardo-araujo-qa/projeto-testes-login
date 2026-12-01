# CT-009 — Validar bloqueio temporário após tentativas consecutivas de login inválido

## 1. Identificação

- **ID:** CT-009
- **Título:** Validar bloqueio temporário após tentativas consecutivas de login inválido
- **Módulo:** Autenticação
- **Tipo de teste:** Funcional
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA
- **Status final:** APROVADO (PASS)
## 2. Objetivo

Verificar se o sistema controla corretamente as tentativas consecutivas de autenticação com senha incorreta, aplicando um bloqueio temporário de 5 minutos após três tentativas inválidas e permitindo novas tentativas após o término desse período.

## 3. Pré-condições

- O aplicativo deve estar instalado e aberto na tela de login.
- Deve existir um usuário previamente cadastrado.
- O usuário deve possuir um endereço de e-mail válido.
- O dispositivo deve possuir conexão com a internet.
- O sistema deve estar configurado para bloquear temporariamente novas tentativas após três tentativas consecutivas com senha incorreta.
- O tempo de bloqueio temporário deve ser de 5 minutos.

## 4. Dados de teste

- **E-mail:** eduardo.teste@email.com
- **Senha correta:** Senha@123
- **Senha incorreta:** SenhaErrada@123
- **Quantidade de tentativas para bloqueio:** 3 tentativas consecutivas com senha incorreta.
- **Tempo de bloqueio:** 5 minutos.
- **Conexão:** Internet ativa.

*Dados fictícios utilizados exclusivamente para o exercício.*

## 5. Cenários de teste

### CT-009.1 — Bloqueio após três tentativas consecutivas com senha incorreta

**Passos para execução:**

1. Acessar a tela de login.
2. Informar o e-mail válido e cadastrado.
3. Informar uma senha incorreta.
4. Clicar no botão de login.
5. Repetir o procedimento até completar três tentativas consecutivas com senha incorreta.
6. Observar o comportamento do sistema.

**Resultado esperado:**

O sistema deve rejeitar as três tentativas, bloquear temporariamente novas tentativas por 5 minutos e apresentar uma mensagem informativa.

**Resultado obtido:**

O sistema aplicou o bloqueio temporário após três tentativas consecutivas com senha incorreta, apresentou a mensagem informativa e desabilitou o botão de login.

**Status:** APROVADO (PASS)

**Observação:** Resultado baseado em cenário simulado.

### CT-009.2 — Login permitido após duas tentativas incorretas e uma correta

**Passos para execução:**

1. Acessar a tela de login.
2. Informar o e-mail válido e cadastrado.
3. Realizar duas tentativas consecutivas com senha incorreta.
4. Na terceira tentativa, informar a senha correta.
5. Clicar no botão de login.

**Resultado esperado:**

O sistema deve permitir a autenticação, direcionar o usuário para a área principal e reiniciar o contador de tentativas incorretas.

**Resultado obtido:**

Após duas tentativas consecutivas com senha incorreta, o usuário informou a senha correta na terceira tentativa. O sistema permitiu a autenticação, direcionou o usuário para a área principal e reiniciou o contador de tentativas incorretas.

**Status:** APROVADO (PASS)

**Observação:** Resultado baseado em cenário simulado.

### CT-009.3 — Bloqueio mantido durante o período de bloqueio temporário

**Passos para execução:**

1. Realizar três tentativas consecutivas com senha incorreta.
2. Aguardar o bloqueio temporário ser aplicado.
3. Antes do término dos 5 minutos, informar a senha correta.
4. Tentar realizar o login.

**Resultado esperado:**

O sistema deve manter o bloqueio temporário, impedir a autenticação e apresentar uma mensagem informando que o acesso está temporariamente bloqueado.

**Resultado obtido:**

Após três tentativas consecutivas com senha incorreta, o sistema aplicou o bloqueio temporário de cinco minutos. Após dois minutos, mesmo informando a senha correta, o usuário permaneceu bloqueado e não conseguiu realizar a autenticação.

**Status:** APROVADO (PASS)

**Observação:** Resultado baseado em cenário simulado.

### CT-009.4 — Login permitido após o término do bloqueio temporário

**Passos para execução:**

1. Realizar três tentativas consecutivas com senha incorreta.
2. Aguardar a aplicação do bloqueio temporário.
3. Aguardar o término dos 5 minutos.
4. Informar o e-mail e a senha corretos.
5. Clicar no botão de login.

**Resultado esperado:**

O sistema deve permitir uma nova tentativa de autenticação e direcionar o usuário para a área principal do aplicativo.

**Resultado obtido:**

Após o término do bloqueio temporário de cinco minutos, o usuário informou o e-mail e a senha corretos. O sistema permitiu a autenticação e direcionou o usuário para a área principal do aplicativo.

**Status:** APROVADO (PASS)

**Observação:** Resultado baseado em cenário simulado.

## 6. Resultado obtido

Os quatro cenários executados apresentaram comportamentos correspondentes aos resultados esperados:

- **CT-009.1:** O sistema aplicou o bloqueio temporário após três tentativas consecutivas com senha incorreta.
- **CT-009.2:** O sistema permitiu a autenticação após duas tentativas incorretas e uma tentativa com senha correta.
- **CT-009.3:** O sistema manteve o bloqueio durante o período de cinco minutos, mesmo com a utilização da senha correta.
- **CT-009.4:** Após o término do bloqueio temporário, o sistema permitiu uma nova tentativa de autenticação com as credenciais válidas.

## 7. Resultado obtido

Os quatro cenários foram executados com sucesso. O sistema apresentou os comportamentos esperados em relação ao bloqueio temporário após tentativas consecutivas de login com senha inválida.

- CT-009.1: O sistema bloqueou o acesso após três tentativas consecutivas com senha inválida.
- CT-009.2: O sistema permitiu a autenticação após duas tentativas inválidas e uma tentativa com credenciais corretas.
- CT-009.3: O sistema manteve o bloqueio durante o período de cinco minutos.
- CT-009.4: O sistema permitiu a autenticação após o término do período de bloqueio.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

Todos os quatro cenários apresentaram resultados compatíveis com os respectivos resultados esperados.

## 9. Reteste após correção (quando aplicável)

Não aplicável. Todos os cenários foram aprovados na execução inicial e não houve necessidade de abertura de bug ou reteste.

## 10. Conclusão

O caso de teste foi aprovado na execução inicial. Os resultados confirmaram que o sistema aplica corretamente o bloqueio temporário após tentativas consecutivas de autenticação inválida, respeitando as condições de liberação previstas.

**Histórico de execução:**

- CT-009.1: PASS
- CT-009.2: PASS
- CT-009.3: PASS
- CT-009.4: PASS
- Reteste após correção: Não aplicável
