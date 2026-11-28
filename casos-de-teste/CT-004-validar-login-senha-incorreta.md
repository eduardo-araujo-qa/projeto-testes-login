# CT-004 — Validar login com senha inválida

## 1. Identificação

- **ID:** CT-004
- **Título:** Validar login com senha inválida
- **Módulo:** Autenticação
- **Tipo de teste:** Funcional
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA
- **Status:** A EXECUTAR

## 2. Objetivo

Verificar se o sistema permita que um usuário realize a autenticação utilizando um endereço de e-mail válido e uma senha inválida.

## 3. Pré-condições

- A tela de login deve estar disponível no cenário simulado.
- Deve existir um usuário previamente cadastrado.
- O usuário deve possuir credenciais válidas.

## 4. Dados de teste

- **E-mail:** eduardo.teste@email.com
- **Senha:** incorreta

*Dados fictícios utilizados exclusivamente para o exercício.*

## 5. Passos para execução

1. Acessar a tela de login.
2. Informar um endereço de e-mail válido e previamente cadastrado.
3. Informar uma senha incorreta para o usuário.
4. Clicar no botão de login.
5. Verificar se o sistema impede a autenticação.
6. Verificar se o sistema exibe a mensagem de "Senha incorreta!".

## 6. Resultado esperado

O sistema deve impedir a autenticação do usuário e exibrir a mensagem de "Senha incorreta!"

## 7. Resultado obtido

A preencher durante a execução simulada do exercício.

## 8. Resultado da execução

Status: A EXECUTAR
