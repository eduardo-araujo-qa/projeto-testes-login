# CT-001 — Validar formato do e-mail no login

## 1. Identificação

- **ID:** CT-001
- **Título:** Validar formato do e-mail no login
- **Módulo:** Autenticação
- **Tipo de teste:** Funcional
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA
- **Status final:** APROVADO (PASS após reteste)

## 2. Objetivo

Verificar se o sistema identifica um endereço de e-mail com formato inválido e impede o prosseguimento da tentativa de autenticação.

## 3. Pré-condição

A tela de login deve estar disponível no cenário simulado.

## 4. Dados de teste

- **Campo e-mail:** endereço em formato inválido.
- **Campo senha:** preenchimento conforme necessário para realizar o cenário.

## 5. Passos para execução

1. Acessar a tela de login.
2. Informar um endereço de e-mail com formato inválido.
3. Preencher o campo de senha.
4. Acionar o botão de login.
5. Verificar o comportamento apresentado pelo sistema.

## 6. Resultado esperado

O sistema deve impedir a tentativa de autenticação e apresentar uma mensagem informando que o e-mail é inválido.

## 7. Resultado obtido

No cenário simulado do exercício, o sistema permitiu prosseguir com a tentativa de autenticação, sem apresentar mensagem de validação do formato do e-mail.

## 8. Resultado da execução

**Status: REPROVADO (FAIL)**

O comportamento apresentado não correspondeu ao resultado esperado, pois o sistema permitiu prosseguir com a tentativa de autenticação utilizando um endereço de e-mail em formato inválido.

## 9. Reteste após correção (quando aplicável)

**Resultado obtido no reteste:**

O sistema identificou o e-mail inválido, bloqueou a tentativa de autenticação e apresentou a mensagem de validação esperada.

**Status do reteste: APROVADO (PASS)**

O comportamento apresentado no reteste correspondeu ao resultado esperado.

## 10. Conclusão

A correção simulada foi validada com sucesso por meio do reteste. O sistema passou a identificar endereços de e-mail em formato inválido e impedir a tentativa de autenticação.

**Histórico de execução:**

- Execução inicial: FAIL
- Bug relacionado: BR-001
- Reteste após correção: PASS
- Resultado final: PASS após reteste
