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

## 4. Dados de teste

- **E-mail:** eduardo.teste@email.com
- **Senha:** Senha@123

*Dados fictícios utilizados exclusivamente para o exercício.*

## 5. Passos para execução

1. Acessar a tela de login.
2. Informar um endereço de e-mail válido e previamente cadastrado.
3. Informar a senha correspondente ao usuário.
4. Simular falha de conexão com a internet, desabilitando o acesso a internet.
5. Clicar no botão de login.
6. Verificar se o sistema permite a autenticação.
7. Verificar se o sistema exibe a mensagem de, "Não foi possível conectar. Verifique sua conexão com a internet e tente novamente.".
8. Restabelecer o acesso a internet.
9. Clicar novamente no botão de login.
10. Verificar se o usuário é direcionado para a área principal do aplicativo.

## 6. Resultado esperado

Quando o sistema estiver sem de acesso sem internet o sistema deve:
1. Impedir a autenticação do usuário.
2. Exibir mensagem de. "Não foi possível conectar. Verifique sua conexão com a internet e tente novamente.".
Após a restabelecimento de acesso a internet o sistema deve:
1. Autenticar do usuário.
2. Direcionar para a área principal do aplicativo.

## 7. Resultado obtido

A preencher durante a execução simulada do exercício.

## 8. Resultado da execução

**Status: A EXECUTAR**
