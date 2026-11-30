# CT-007 — Validar login sem acesso a internet

## 1. Identificação

- **ID:** CT-007
- **Título:** Validar login sem acesso a internet
- **Módulo:** Autenticação
- **Tipo de teste:** Funcional
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA
- **Status:** A EXECUTAR

## 2. Objetivo

Verificar o comportamento do sistema ao ficar sem acesso a internet durante o processo de login.

## 3. Pré-condições

- A tela de login deve estar disponível no cenário simulado.
- Deve existir um usuário previamente cadastrado.
- O usuário deve possuir credenciais válidas.
- O dispositivo deve estar conectado à internet antes do início do teste.

## 4. Dados de teste

- **E-mail:** eduardo.teste@email.com
- **Senha:** Senha@123

*Dados fictícios utilizados exclusivamente para o exercício.*

## 5. Passos para execução

## 5. Passos para execução

1. Acessar a tela de login.
2. Informar um endereço de e-mail válido e previamente cadastrado.
3. Informar a senha correspondente ao usuário.
4. Simular uma falha de conexão com a internet, desabilitando o acesso à rede.
5. Clicar no botão de login.
6. Verificar se o sistema impede a autenticação enquanto estiver sem conexão.
7. Verificar se o sistema exibe a mensagem: "Não foi possível conectar. Verifique sua conexão com a internet e tente novamente."
8. Restabelecer o acesso à internet.
9. Clicar novamente no botão de login.
10. Verificar se o usuário é direcionado para a área principal do aplicativo.

## 6. Resultado esperado

**Durante a ausência de conexão com a internet:**

1. O sistema deve impedir a autenticação do usuário.
2. Deve exibir a mensagem: "Não foi possível conectar. Verifique sua conexão com a internet e tente novamente."

**Após o restabelecimento da conexão:**

1. O sistema deve permitir a autenticação com as credenciais válidas.
2. O usuário deve ser direcionado para a área principal do aplicativo.

## 7. Resultado obtido

A preencher durante a execução simulada do exercício.

## 8. Resultado da execução

**Status: A EXECUTAR**

## 7. Resultado obtido

**Durante a ausência de conexão com a internet:**

1. O sistema impediu a autenticação do usuário.
2. Exibiu a mensagem: "Não foi possível conectar. Verifique sua conexão com a internet e tente novamente."

**Após o restabelecimento da conexão:**

1. O sistema permitiu a autenticação com as credenciais válidas.
2. O usuário foi direcionado para a área principal do aplicativo.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu aos resultados esperados.
