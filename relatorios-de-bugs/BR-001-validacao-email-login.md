# BR-001 — Falha na validação do formato do e-mail no login

## 1. Identificação do defeito

- **ID:** BR-001
- **Título:** Sistema permite prosseguir com e-mail em formato inválido
- **Módulo:** Autenticação
- **Caso de teste relacionado:** CT-001
- **Ambiente:** Aplicativo mobile — cenário simulado
- **Severidade:** Média
- **Prioridade:** Baixa
- **Tipo:** Defeito funcional
- **Origem:** Exercício prático de estudo de QA
- **Status inicial:** ABERTO (OPEN)

## 2. Descrição

Durante a execução simulada do CT-001, foi identificado que o sistema permite prosseguir com a tentativa de autenticação mesmo quando o endereço de e-mail informado apresenta formato inválido.

O sistema também não apresenta uma mensagem de validação para orientar o usuário.

## 3. Pré-condições

A tela de login deve estar disponível no cenário simulado.

## 4. Passos para reproduzir

1. Acessar a tela de login.
2. Informar um endereço de e-mail em formato inválido.
3. Preencher o campo de senha.
4. Clicar no botão de login.
5. Observar o comportamento do sistema.

## 5. Resultado esperado

O sistema deve bloquear a tentativa de autenticação e apresentar uma mensagem informando que o e-mail é inválido.

## 6. Resultado obtido

No cenário simulado, o sistema permitiu prosseguir com a tentativa de autenticação sem apresentar mensagem de validação do formato do e-mail.

## 7. Impacto

O comportamento pode permitir que dados inválidos avancem no fluxo de autenticação, prejudicando a validação dos dados informados pelo usuário.

## 8. Evidências

Não há captura de tela de um aplicativo real. O registro foi elaborado com base no exercício prático simulado.

## 9. Status do defeito

**Status inicial:** ABERTO (OPEN)

Após a correção simulada e a aprovação no reteste do CT-001, o defeito foi encerrado.

**Status final:** FECHADO (CLOSED)

## 10. Reteste e encerramento

- **Data do reteste:** 28/11/2026
- **Caso de teste executado:** CT-001
- **Resultado do reteste:** APROVADO (PASS)
- **Resultado esperado:** Atendido.
- **Resultado obtido:** O sistema identificou o e-mail inválido, bloqueou a tentativa de autenticação e apresentou a mensagem de validação.

**Status final:** FECHADO (CLOSED)

**Justificativa:** A correção foi validada por meio do reteste, apresentando o comportamento esperado.
