# CT-002 — Validar campos obrigatórios no login

## 1. Identificação

- **ID:** CT-002
- **Título:** Validar campos obrigatórios no login
- **Módulo:** Autenticação
- **Tipo de teste:** Funcional
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA
- **Status final:** APROVADO (PASS)

## 2. Objetivo

Verificar se o sistema impede a tentativa de autenticação quando os campos obrigatórios de e-mail e senha não são preenchidos.

## 3. Pré-condições

- A tela de login deve estar disponível no cenário simulado.
- O usuário deve estar na tela de autenticação.

## 4. Dados de teste

- **E-mail:** Em branco.
- **Senha:** Em branco.

## 5. Passos para execução

1. Acessar a tela de login.
2. Deixar o campo de e-mail vazio.
3. Deixar o campo de senha vazio.
4. Clicar no botão de login.
5. Verificar o comportamento apresentado pelo sistema.

## 6. Resultado esperado

O sistema deve impedir a tentativa de autenticação e informar que os campos obrigatórios precisam ser preenchidos.

## 7. Resultado obtido

O sistema identificou que os campos de e-mail e senha estavam vazios, bloqueou a tentativa de autenticação e apresentou a mensagem: "Preencha todos os campos obrigatórios".

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu ao resultado esperado.

## 9. Reteste após correção (quando aplicável)

Não aplicável. O teste foi aprovado na execução inicial e não houve necessidade de abertura de bug ou reteste.

## 10. Conclusão

O caso de teste foi aprovado na execução inicial, atendendo aos critérios definidos no resultado esperado.

**Histórico de execução:**

- Execução inicial: PASS
- Reteste após correção: Não aplicável
