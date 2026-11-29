
# CT-006 — Validar comportamento do botão de login durante o processamento da autenticação.

## 1. Identificação

- **ID:** CT-006
- **Título:** Validar comportamento do botão de login durante o processamento da autenticação.
- **Módulo:** Autenticação
- **Tipo de teste:** Funcional
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA
- **Status:** A EXECUTAR

## 2. Objetivo

Verificar se o botão de login fica temporariamente desabilitado e apresenta um indicador de carregamento enquanto o sistema processa a autenticação.

## 3. Pré-condições

- A tela de login deve estar disponível no cenário simulado.
- O campo de senha deve estar disponível para preenchimento.
- Deve existir um usuário previamente cadastrado.
- O usuário deve possuir credenciais válidas.

## 4. Dados de teste

- **Campo e-mail:** eduardo.teste@email.com
- **Campo senha:** Senha@123

*Dados fictícios utilizados exclusivamente para o exercício.*

## 5. Passos para execução

1. Acessar a tela de login.
2. Informar um endereço de e-mail com formato válido e previamente cadastrado.
3. Preencher o campo de senha.
4. Clicar no botão de entrar.
5. Verificar se o botão de entrar fica temporariamente desabilitado.
6. Verificar se sistema apresenta um indicador de carregamento enquanto o sistema processa a autenticação.
7. Clicar novamente no ícone de olho.
8. Verificar se a senha volta a ficar mascarada.

## 6. Resultado esperado

O sistema deve apresentar a senha inicialmente de forma mascarada. Ao clicar no ícone de olho, deve exibir a senha em texto. Ao clicar novamente, deve ocultá-la.

## 7. Resultado obtido

A preencher durante a execução simulada do exercício.

## 8. Resultado da execução

**Status: A EXECUTAR**

## 7. Resultado obtido

O sistema apresentou a senha de forma mascarada inicialmente. Ao clicar no ícone de olho, exibiu a senha em texto. Ao clicar novamente no ícone, voltou a apresentar a senha de forma mascarada.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado.
