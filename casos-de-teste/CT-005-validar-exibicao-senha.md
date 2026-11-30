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

Verificar se o sistema apresenta a senha inicialmente de forma mascarada e permite sua visualização após o usuário clicar no ícone de olho.

## 3. Pré-condições

- A tela de login deve estar disponível no cenário simulado.
- O campo de senha deve estar disponível para preenchimento.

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

O sistema deve apresentar a senha inicialmente de forma mascarada. Ao clicar no ícone de olho, deve exibir a senha em texto. Ao clicar novamente, deve ocultá-la.

## 7. Resultado obtido — Execução inicial

A preencher durante a execução simulada do exercício.
                  |
                  v
O sistema apresentou a senha de forma mascarada inicialmente. Ao clicar no ícone de olho, exibiu a senha em texto. Ao clicar novamente no ícone, voltou a apresentar a senha de forma mascarada.

## 8. Resultado da execução

**Status: A EXECUTAR**
          |
          v
**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado.

## 7. Resultado obtido

O sistema apresentou a senha de forma mascarada inicialmente. Ao clicar no ícone de olho, exibiu a senha em texto. Ao clicar novamente no ícone, voltou a apresentar a senha de forma mascarada.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado.
