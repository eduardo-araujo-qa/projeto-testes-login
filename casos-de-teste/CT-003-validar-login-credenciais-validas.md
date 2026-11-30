# CT-003 — Validar login com credenciais válidas

## 1. Identificação

- **ID:** CT-003
- **Título:** Validar login com credenciais válidas
- **Módulo:** Autenticação
- **Tipo de teste:** Funcional
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA
- **Status final:** APROVADO (PASS)

## 2. Objetivo

Verificar se o sistema permite que um usuário realize a autenticação utilizando um endereço de e-mail e uma senha válidos.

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
4. Clicar no botão de login.
5. Verificar se o sistema permite a autenticação.
6. Verificar se o usuário é direcionado para a área principal do aplicativo.

## 6. Resultado esperado

O sistema deve validar as credenciais informadas, permitir a autenticação e direcionar o usuário para a área principal do aplicativo.

## 7. Resultado obtido

O sistema validou corretamente as credenciais informadas, realizou a autenticação do usuário com sucesso e o direcionou para a área principal do aplicativo.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado.

## 9. Reteste após correção (quando aplicável)

Não aplicável. O teste foi aprovado na execução inicial e não houve necessidade de abertura de bug ou reteste.

## 10. Conclusão

O caso de teste foi aprovado na execução inicial, confirmando que o sistema permite a autenticação de usuários com credenciais válidas e realiza o direcionamento para a área principal do aplicativo.

**Histórico de execução:**

- Execução inicial: PASS
- Reteste após correção: Não aplicável
