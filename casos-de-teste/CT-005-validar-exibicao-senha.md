# CT-005 — Validar exibição de senha oculta por caracteres mascarados

## 1. Identificação

- **ID:** CT-005
- **Título:** Validar exibição de senha oculta por caracteres mascarados
- **Módulo:** Autenticação
- **Tipo de teste:** Funcional
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA
- **Status:** A EXECUTAR

## 2. Objetivo

Verificar se o sistema apresenta a senha digitada no campo após o usuário clicar no ícone com símbolo de "olho".

## 3. Pré-condição

A tela de login deve estar disponível no cenário simulado.

## 4. Dados de teste

- **Campo e-mail:** eduardo.teste@email.com
- **Campo senha:** Senha@123
  
## 5. Passos para execução

1. Acessar a tela de login.
2. Informar um endereço de e-mail com formato válido.
3. Preencher o campo de senha.
4. Clicar no ícone de "olho".
5. Verificar se a senha é apresentada sem o mascaramento.

## 6. Resultado esperado

O sistema deve apresentar a senha digitada sem o mascaramento por asteristicos.

## 7. Resultado obtido

No cenário simulado do exercício, o sistema permitiu prosseguir com a tentativa de autenticação, sem apresentar mensagem de validação do formato do e-mail.

## 8. Resultado da execução

**Status: REPROVADO (FAIL)**

O comportamento apresentado não correspondeu ao resultado esperado.

