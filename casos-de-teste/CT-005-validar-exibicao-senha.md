# CT-005 — Validar exibição e ocultação da senha

## 1. Identificação

- **ID:** CT-005
- **Título:** Validar exibição e ocultação da senha
- **Módulo:** Autenticação
- **Tipo de teste:** Funcional
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA
- **Status:** A EXECUTAR

## 2. Objetivo

Verificar se o sistema permite uma nova tentativa de autenticação após o restabelecimento da conexão com a internet, sem exigir que o usuário reinicie o aplicativo.

## 3. Pré-condições

- O aplicativo deve estar aberto na tela de login.
- Deve existir um usuário previamente cadastrado.
- O usuário deve possuir credenciais válidas.
- O dispositivo deve estar sem conexão à internet.

## 4. Dados de teste

- **Campo e-mail:** eduardo.teste@email.com
- **Campo senha:** Senha@123

*Dados fictícios utilizados exclusivamente para o exercício.*

## 5. Passos para execução

1. Acessar a tela de login.
2. Informar um endereço de e-mail com formato válido.
3. Preencher o campo de senha.
4. Verificar se a senha está apresentada de forma mascarada.
5. Clicar no ícone de olho.
6. Verificar se a senha é apresentada sem mascaramento.
7. Clicar novamente no ícone de olho.
8. Verificar se a senha volta a ficar mascarada.

## 6. Resultado esperado

Após o restabelecimento da conexão com a internet:

1. O sistema deve permitir uma nova tentativa de autenticação.
2. O usuário deve conseguir realizar o login com as credenciais válidas.
3. O aplicativo deve direcionar o usuário para a área principal, sem exigir que seja reiniciado.

## 7. Resultado obtido

A preencher durante a execução simulada do exercício.

## 8. Resultado da execução

**Status: A EXECUTAR**

## 7. Resultado obtido

O sistema apresentou a senha de forma mascarada inicialmente. Ao clicar no ícone de olho, exibiu a senha em texto. Ao clicar novamente no ícone, voltou a apresentar a senha de forma mascarada.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado.
