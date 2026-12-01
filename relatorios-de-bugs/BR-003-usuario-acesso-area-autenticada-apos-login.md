# BR-003 — Usuário consegue acessar a área autenticada após realizar logout

## 1. Identificação do defeito

- **ID:** BR-003
- **Título:** Usuário consegue acessar a área autenticada após realizar logout utilizando o botão voltar do Android.
- **Módulo:** Autenticação
- **Caso de teste relacionado:** CT-010.1
- **Ambiente:** Aplicativo mobile — cenário simulado
- **Severidade:** Alta
- **Prioridade:** Alta
- **Tipo:** Bug funcional
- **Origem:** Exercício prático de estudo de QA
- **Status inicial:** ABERTO (OPEN)

## 2. Descrição do defeito

Após realizar logout e retornar à tela de login, o usuário consegue acessar novamente a área principal do aplicativo ao pressionar o botão voltar do Android, sem informar suas credenciais.

## 3. Pré-condições

- Aplicativo instalado e aberto.
- Usuário previamente cadastrado.
- Usuário autenticado na área principal.

## 4. Passos para reproduzir

1. Abrir o aplicativo.
2. Realizar login com credenciais válidas.
3. Acessar a área principal.
4. Selecionar a opção Sair (Logout).
5. Aguardar o redirecionamento para a tela de login.
6. Pressionar o botão voltar do Android.

## 5. Resultado esperado

O sistema deve encerrar a sessão e impedir o acesso à área autenticada após o logout. Ao pressionar o botão voltar, o usuário não deve conseguir retornar à área principal sem realizar uma nova autenticação.

## 6. Resultado obtido

Após realizar logout e pressionar o botão voltar do Android, o aplicativo permite que o usuário retorne à área principal, mantendo o acesso à área autenticada sem solicitar novamente suas credenciais.

## 7. Classificação do defeito

- **Severidade:** Alta
- **Prioridade:** Alta
- **Tipo:** Defeito funcional relacionado ao fluxo de autenticação e encerramento de sessão.

## 8. Impacto

O defeito compromete a segurança do fluxo de autenticação, pois permite que a área autenticada seja acessada novamente após o logout, sem uma nova autenticação.

Esse comportamento pode expor informações ou funcionalidades restritas a usuários autenticados, especialmente quando outra pessoa tem acesso ao dispositivo.

## 9. Observação

Registro elaborado com base em um cenário simulado de estudo de QA. Não representa um defeito encontrado em aplicativo real.

## 10. Reteste após correção

**Caso de teste relacionado:** CT-010.1

**Resultado esperado:**

Após realizar logout, o usuário deve permanecer na tela de login ao pressionar o botão voltar, sem conseguir acessar a área autenticada.

**Resultado obtido:**

Após a correção simulada, o usuário realizou logout e retornou à tela de login. Ao pressionar o botão voltar do Android, permaneceu na tela de login, sem conseguir acessar a área autenticada.

**Status do reteste:** APROVADO (PASS)

**Status final do bug:** FECHADO (CLOSED)

**Justificativa do encerramento:**

A correção simulada foi validada por meio do reteste do CT-010.1. O comportamento esperado foi apresentado, impedindo o retorno à área autenticada após o logout.

**Observação:** Correção e reteste realizados por meio de simulação didática, sem intervenção em aplicativo real.
