
# BR-004 — Sistema permite autenticação com o campo de senha vazio

## 1. Identificação do defeito

- **ID:** BR-004
- **Título:** Sistema permite autenticação com o campo de senha vazio
- **Módulo:** Autenticação
- **Caso de teste relacionado:** CT-002.2
- **Ambiente:** Aplicativo mobile — cenário simulado
- **Severidade:** Alta
- **Prioridade:** Alta
- **Tipo:** Defeito funcional
- **Origem:** Exercício prático de estudo de QA
- **Status inicial:** ABERTO (OPEN)

## 2. Descrição

Durante a execução simulada do CT-002.2, foi identificado que o sistema apresenta uma mensagem de erro quando o campo de senha está vazio, mas mesmo assim permite que o usuário entre no aplicativo.

Esse comportamento está em desacordo com a regra de obrigatoriedade do campo de senha.

## 3. Pré-condições

- A tela de login deve estar disponível no cenário simulado.
- O usuário deve estar na tela de autenticação.

## 4. Passos para reproduzir

1. Acessar a tela de login.
2. Preencher o campo de e-mail com um endereço válido.
3. Deixar o campo de senha vazio.
4. Clicar no botão de login.
5. Observar o comportamento do sistema.

## 5. Resultado esperado

O sistema deve impedir a tentativa de autenticação e apresentar uma mensagem informando que o campo de senha é obrigatório.

## 6. Resultado obtido

No cenário simulado, o sistema apresentou uma mensagem de erro, mas permitiu que o usuário entrasse no aplicativo mesmo com o campo de senha vazio.

## 7. Impacto

O comportamento compromete a regra de autenticação, pois permite o acesso ao aplicativo sem o preenchimento de um campo obrigatório.

## 8. Evidências

Não há captura de tela de um aplicativo real. O registro foi elaborado com base no exercício prático simulado.

## 9. Status do defeito

**Status inicial:** ABERTO (OPEN).

Após a correção simulada e a aprovação no reteste do CT-002.2, o defeito foi encerrado.

**Status final:** FECHADO (CLOSED).

## 10. Reteste e encerramento

- **Caso de teste executado:** CT-002.2
- **Resultado do reteste:** APROVADO (PASS)
- **Resultado esperado:** O sistema deve bloquear a autenticação quando a senha estiver vazia.
- **Resultado obtido:** O sistema bloqueou a autenticação e apresentou a mensagem: "Preencha o campo de senha".

**Status final:** FECHADO (CLOSED).

**Justificativa:** A correção simulada foi validada por meio do reteste, apresentando o comportamento esperado.
