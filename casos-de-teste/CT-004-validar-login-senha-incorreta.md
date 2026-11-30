# CT-004 — Validar login com senha inválida

## 1. Identificação

- **ID:** CT-004
- **Título:** Validar login com senha inválida
- **Módulo:** Autenticação
- **Tipo de teste:** Funcional
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA
- **Status final:** APROVADO (PASS)

## 2. Objetivo

Verificar se o sistema impede a autenticação quando o usuário informa um endereço de e-mail válido e uma senha incorreta.

## 3. Pré-condições

- A tela de login deve estar disponível no cenário simulado.
- Deve existir um usuário previamente cadastrado.
- O usuário deve possuir credenciais válidas.

## 4. Dados de teste

- **E-mail:** eduardo.teste@email.com
- **Senha:** SenhaErrada@123

*Dados fictícios utilizados exclusivamente para o exercício.*

## 5. Passos para execução

1. Acessar a tela de login.
2. Informar um endereço de e-mail válido e previamente cadastrado.
3. Informar uma senha incorreta para o usuário.
4. Clicar no botão de login.
5. Verificar se o sistema impede a autenticação.
6. Verificar se o sistema exibe a mensagem de "Senha incorreta!".

## 6. Resultado esperado

O sistema deve impedir a autenticação do usuário e apresentar a mensagem: "Senha incorreta!".

## 7. Resultado obtido

O sistema identificou que a senha informada estava incorreta, bloqueou a tentativa de autenticação e apresentou a mensagem: "Senha incorreta!".

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado, impedindo o acesso ao aplicativo com uma senha inválida.

## 9. Reteste após correção (quando aplicável)

Não aplicável. O teste foi aprovado na execução inicial e não houve necessidade de abertura de bug ou reteste.

## 10. Conclusão

O caso de teste foi aprovado na execução inicial, confirmando que o sistema impede a autenticação de usuários que informam uma senha incorreta.

**Histórico de execução:**

- Execução inicial: PASS
- Reteste após correção: Não aplicável
