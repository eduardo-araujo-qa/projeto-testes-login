# BR-002 — Falha na validação do login após a reconexão com a internet

## 1. Identificação do defeito

- **ID:** BR-002
- **Título:** Sistema não permite uma nova tentativa de autenticação, após restabelecimento da conexão. 
- **Módulo:** Autenticação
- **Caso de teste relacionado:** CT-008
- **Ambiente:** Aplicativo mobile — cenário simulado
- **Severidade:** Alta
- **Prioridade:** Média
- **Tipo:** Defeito funcional
- **Origem:** Exercício prático de estudo de QA
- **Status:** ABERTO (OPEN)

## 2. Descrição do defeito

Durante a execução simulada do CT-008, foi identificado que o sistema não permitiu uma nova tentativa de autenticação após o restabelecimento da conexão com a internet.

O botão de login permaneceu desabilitado e o indicador de carregamento continuou sendo exibido. Para conseguir realizar o login, o usuário precisou fechar e abrir novamente o aplicativo.

## 3. Pré-condição

- O aplicativo deve estar aberto na tela de login.
- Deve existir um usuário previamente cadastrado.
- O usuário deve possuir credenciais válidas.
- O dispositivo deve estar sem conexão à internet no início da reprodução do defeito.

## 4. Passos para reproduzir

1. Acessar a tela de login.
2. Informar um endereço de e-mail válido e previamente cadastrado.
3. Informar a senha correspondente ao usuário.
4. Com o dispositivo sem conexão à internet, clicar no botão de login.
5. Observar a mensagem: "Não foi possível conectar. Verifique sua conexão com a internet e tente novamente."
6. Restabelecer a conexão com a internet.
7. Fechar a mensagem de falha na conexão.
8. Tentar clicar novamente no botão de login
9. Observar que o botão de login permanece desabilitado.
10. Observar que o indicador de carregamento continua sendo exibido.

## 5. Resultado esperado

Após o restabelecimento da conexão com a internet:

1. O sistema deve permitir uma nova tentativa de autenticação.
2. O usuário deve conseguir realizar o login com as credenciais válidas.
3. O aplicativo deve direcionar o usuário para a área principal, sem exigir que seja reiniciado.

## 6. Resultado obtido

No cenário simulado do exercício, após o restabelecimento da conexão com a internet, o sistema não permitiu uma nova tentativa de autenticação.

O botão de login permaneceu desabilitado e o indicador de carregamento continuou sendo exibido. Para conseguir realizar uma nova tentativa de login, o usuário precisou fechar e abrir novamente o aplicativo.

## 7. Impacto

O defeito compromete uma funcionalidade importante do aplicativo, impedindo que o usuário realize uma nova tentativa de autenticação após o restabelecimento da conexão com a internet. Isso pode gerar frustração, dificuldade de acesso e aumento da demanda por suporte técnico.

## 8. Evidências

- Evidência EVD-008-01: o botão de login permanece desabilitado após o fechamento da mensagem de erro e o restabelecimento da conexão com a internet.
- Evidência EVD-008-02: o indicador de carregamento permaneceu ativo após a reconexão.

Observação: Não há captura de tela de um aplicativo real. O registro foi elaborado com base no exercício prático simulado.

## 9. Status do defeito

**ABERTO (OPEN)**

Aguardando análise e correção no cenário proposto.
