# CT-007 — Validar login sem acesso à internet

## 1. Identificação

- **ID:** CT-007
- **Título:** Validar login sem acesso à internet
- **Módulo:** Autenticação
- **Tipo de teste:** Funcional
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA
- **Status final:** APROVADO (PASS)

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

1. Acessar a tela de login.
2. Informar um endereço de e-mail válido e previamente cadastrado.
3. Informar a senha correspondente ao usuário.
4. Simular uma falha de conexão com a internet, desabilitando o acesso à rede.
5. Clicar no botão de login.
6. Verificar se o sistema impede a autenticação enquanto estiver sem conexão.
7. Verificar se o sistema exibe a mensagem: "Não foi possível conectar. Verifique sua conexão com a internet e tente novamente."

## 6. Resultado esperado

Durante a ausência de conexão com a internet:

1. O sistema deve impedir a autenticação do usuário.
2. Deve exibir a mensagem: "Não foi possível conectar. Verifique sua conexão com a internet e tente novamente."

## 7. Resultado obtido

Durante a ausência de conexão com a internet:

1. O sistema impediu a autenticação do usuário.
2. Exibiu a mensagem: "Não foi possível conectar. Verifique sua conexão com a internet e tente novamente."

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu aos resultados esperados, impedindo a autenticação durante a ausência de conexão com a internet e exibindo a mensagem informativa.

## 9. Reteste após correção (quando aplicável)

Não aplicável. O teste foi aprovado na execução inicial e não houve necessidade de abertura de bug ou reteste.

## 10. Conclusão

O caso de teste foi aprovado na execução inicial, confirmando que o sistema impede tentativas de autenticação quando o dispositivo está sem acesso à internet e apresenta uma mensagem informando o problema de conexão.

**Histórico de execução:**

- Execução inicial: PASS
- Reteste após correção: Não aplicável
