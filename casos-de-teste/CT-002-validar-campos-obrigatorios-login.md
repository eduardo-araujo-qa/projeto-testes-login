# CT-002 — Validar campos obrigatórios no login

## 1. Identificação

- **ID:** CT-002
- **Título:** Validar campos obrigatórios no login
- **Módulo:** Autenticação
- **Tipo de teste:** Funcional
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA
- **Status final:** APROVADO (PASS após reteste)

## 2. Objetivo

Verificar se o sistema impede a tentativa de autenticação quando um ou ambos os campos obrigatórios de e-mail e senha não são preenchidos.

## 3. Pré-condições

- A tela de login deve estar disponível no cenário simulado.
- O usuário deve estar na tela de autenticação.

## 4. Dados de teste

| Cenário | E-mail | Senha |
|---|---|---|
| CT-002.1 | Em branco | Em branco |
| CT-002.2 | E-mail válido | Em branco |
| CT-002.3 | Em branco | Preenchida |

## 5. Passos para execução

### CT-002.1 — Ambos os campos vazios
1. Acessar a tela de login.
2. Deixar o campo de e-mail vazio.
3. Deixar o campo de senha vazio.
4. Clicar no botão de login.
5. Verificar o comportamento apresentado pelo sistema.

### CT-002.2 — Senha vazia
1. Acessar a tela de login.
2. Preencher o campo de e-mail com um endereço válido.
3. Deixar o campo de senha vazio.
4. Clicar no botão de login.
5. Verificar o comportamento apresentado pelo sistema.

### CT-002.3 — E-mail vazio
1. Acessar a tela de login.
2. Deixar o campo de e-mail vazio.
3. Preencher o campo de senha.
4. Clicar no botão de login.
5. Verificar o comportamento apresentado pelo sistema.

## 6. Resultado esperado

Em todos os cenários, o sistema deve impedir a tentativa de autenticação e apresentar uma mensagem informando qual campo obrigatório precisa ser preenchido.

## 7. Resultado obtido

- **CT-002.1:** O sistema identificou que os campos de e-mail e senha estavam vazios, bloqueou a tentativa de autenticação e apresentou a mensagem: "Preencha todos os campos obrigatórios".
- **CT-002.2 — Execução inicial:** O sistema apresentou uma mensagem de erro, mas permitiu a entrada no aplicativo mesmo com a senha vazia.
- **CT-002.2 — Reteste:** Após a correção simulada, o sistema bloqueou a autenticação e apresentou a mensagem: "Preencha o campo de senha".
- **CT-002.3:** O sistema bloqueou a autenticação e apresentou a mensagem informando que o e-mail é obrigatório.

## 8. Resultado da execução

| Cenário | Execução inicial | Reteste | Resultado final |
|---|---|---|---|
| CT-002.1 | PASS | Não aplicável | PASS |
| CT-002.2 | FAIL | PASS | PASS |
| CT-002.3 | PASS | Não aplicável | PASS |

**Status geral:** APROVADO (PASS após reteste).

## 9. Reteste após correção

O cenário CT-002.2 apresentou falha na execução inicial e foi relacionado ao BR-004.

Após a correção simulada, o reteste foi realizado e o sistema apresentou o comportamento esperado, bloqueando a autenticação quando a senha estava vazia.

**Resultado do reteste:** APROVADO (PASS).

## 10. Conclusão

O caso de teste foi aprovado após a validação dos três cenários. O defeito identificado no CT-002.2 foi corrigido no cenário simulado e aprovado durante o reteste.

**Histórico de execução:**

- CT-002.1: PASS na execução inicial.
- CT-002.2: FAIL na execução inicial.
- BR-004: Aberto para correção simulada.
- CT-002.2: PASS após reteste.
- CT-002.3: PASS na execução inicial.
- Resultado final do CT-002: PASS após reteste.
