# CT-006 — Validar comportamento do botão de login durante o processamento da autenticação.

## 1. Identificação

- **ID:** CT-006
- **Título:** Validar comportamento do botão de login durante o processamento da autenticação.
- **Módulo:** Autenticação
- **Tipo de teste:** Funcional
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA
- **Status final:** APROVADO (PASS)

## 2. Objetivo

Verificar se o botão de login fica temporariamente desabilitado e apresenta um indicador de carregamento enquanto o sistema processa a autenticação.

## 3. Pré-condições

- A tela de login deve estar disponível no cenário simulado.
- O campo de senha deve estar disponível para preenchimento.
- Deve existir um usuário previamente cadastrado.
- O usuário deve possuir credenciais válidas.

## 4. Dados de teste

- **Campo e-mail:** eduardo.teste@email.com
- **Campo senha:** Senha@123

*Dados fictícios utilizados exclusivamente para o exercício.*

## 5. Passos para execução

1. Acessar a tela de login.
2. Informar um endereço de e-mail com formato válido e previamente cadastrado.
3. Informar a senha correspondente ao usuário.
4. Clicar no botão de login.
5. Verificar se o botão de login fica temporariamente desabilitado.
6. Verificar se o sistema apresenta um indicador de carregamento enquanto processa a autenticação.
7. Verificar se, após a autenticação bem-sucedida, o usuário é direcionado para a área principal do aplicativo.

## 6. Resultado esperado

Após clicar no botão de login:

- O botão deve ficar temporariamente desabilitado durante o processamento.
- O sistema deve apresentar um indicador de carregamento enquanto realiza a autenticação.
- Após a autenticação bem-sucedida, o usuário deve ser direcionado para a área principal do aplicativo.

## 7. Resultado obtido

O sistema desabilitou temporariamente o botão de login durante o processamento, evitando novos cliques. Também apresentou o indicador de carregamento enquanto realizava a autenticação e, após a conclusão, direcionou o usuário para a área principal do aplicativo.

## 8. Resultado da execução

**Status: APROVADO (PASS)**

O comportamento apresentado correspondeu aos resultados esperados.

## 9. Reteste após correção (quando aplicável)

Não aplicável. O teste foi aprovado na execução inicial e não houve necessidade de abertura de bug ou reteste.

## 10. Conclusão

O caso de teste foi aprovado na execução inicial, confirmando que o sistema controla corretamente o botão de login durante o processamento da autenticação e apresenta o indicador de carregamento até a conclusão da operação.

**Histórico de execução:**

- Execução inicial: PASS
- Reteste após correção: Não aplicável
