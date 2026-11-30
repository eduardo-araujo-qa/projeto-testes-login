# CT-005 — Validar exibição e ocultação da senha

## 1. Identificação

- **ID:** CT-005
- **Título:** Validar exibição e ocultação da senha
- **Módulo:** Autenticação
- **Tipo de teste:** Funcional
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA
- **Status final:** APROVADO (PASS)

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

## 7. Resultado obtido

O sistema apresentou a senha de forma mascarada inicialmente. Ao clicar no ícone de olho, exibiu a senha em texto. Ao clicar novamente no ícone, voltou a apresentá-la de forma mascarada.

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
