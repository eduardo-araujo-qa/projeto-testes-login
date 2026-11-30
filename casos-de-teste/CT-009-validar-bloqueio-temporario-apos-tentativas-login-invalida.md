# CT-009 — Validar bloqueio temporário após tentativas consecutivas de login inválido

## 1. Identificação

- **ID:** CT-009
- **Título:** Validar bloqueio temporário após tentativas consecutivas de login inválido
- **Módulo:** Autenticação
- **Tipo de teste:** Funcional
- **Abordagem:** Teste manual
- **Origem:** Exercício prático de estudo de QA
- **Status:** A EXECUTAR

## 2. Objetivo

Verificar se o sistema controla corretamente as tentativas consecutivas de autenticação com senha incorreta, aplicando um bloqueio temporário de 5 minutos após três tentativas inválidas e permitindo novas tentativas após o término desse período.

## 3. Pré-condições

- O aplicativo deve estar instalado e aberto na tela de login.
- Deve existir um usuário previamente cadastrado.
- O usuário deve possuir um endereço de e-mail válido.
- O dispositivo deve possuir conexão com a internet.
- O sistema deve estar configurado para bloquear temporariamente novas tentativas após três tentativas consecutivas com senha incorreta.
- O tempo de bloqueio temporário deve ser de 5 minutos.
