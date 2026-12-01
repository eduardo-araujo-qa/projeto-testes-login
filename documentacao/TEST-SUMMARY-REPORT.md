# Test Summary Report — Projeto de Testes de Login Mobile

## 1. Identificação do Projeto

- **Projeto:** Projeto de Testes de Login Mobile
- **Funcionalidade testada:** Login
- **Tipo de teste:** Testes funcionais manuais
- **Ambiente:** Aplicação mobile
- **Plataformas previstas:** Android e iOS
- **Natureza da execução:** Simulada

## 2. Objetivos

Apresentar uma visão consolidada dos resultados dos testes funcionais realizados na funcionalidade de login, incluindo cenários avaliados, resultados obtidos, defeitos identificados, retestes e conclusão geral.

## 3. Escopo dos Testes

Foram avaliados os seguintes comportamentos:

- Validação do formato do e-mail.
- Validação dos campos obrigatórios.
- Autenticação com credenciais válidas.
- Tentativa de autenticação com senha incorreta.
- Exibição e ocultação da senha.
- Processamento do botão de login.
- Tentativa de login sem conexão com a internet.
- Login após restabelecimento da conexão.
- Bloqueio temporário após tentativas inválidas.
- Logout e retorno à tela de login.

## 4. Resultados da Execução

Foram elaborados 10 casos de teste, contemplando um total de 17 cenários.

**Resumo da execução:**

| Indicador | Quantidade |
|---|---:|
| Casos de teste elaborados | 10 |
| Cenários avaliados | 17 |
| Cenários aprovados inicialmente | 13 |
| Cenários reprovados inicialmente | 4 |
| Retestes aprovados | 4 |
| Resultado final dos cenários | 17 PASS |

Os quatro cenários reprovados inicialmente foram associados aos Bug Reports BR-001, BR-002, BR-003 e BR-004.

Após as correções simuladas, os quatro cenários passaram pelos respectivos retestes, todos com resultado aprovado.

## 5. Defeitos Encontrados

Durante a execução dos testes, foram identificados quatro defeitos funcionais:

| Bug Report | Caso de teste relacionado | Status final |
|---|---|---|
| BR-001 | CT-001 | CLOSED |
| BR-002 | CT-008 | CLOSED |
| BR-003 | CT-010.1 | CLOSED |
| BR-004 | CT-002.2 | CLOSED |

Todos os defeitos tiveram suas correções simuladas e passaram pelos respectivos retestes, com resultado aprovado.

## 6. Retestes Realizados

Foram realizados quatro retestes, correspondentes aos cenários que apresentaram resultado FAIL na execução inicial.

| Caso de teste | Resultado inicial | Resultado do reteste |
|---|---|---|
| CT-001 | FAIL | PASS |
| CT-002.2 | FAIL | PASS |
| CT-008 | FAIL | PASS |
| CT-010.1 | FAIL | PASS |

Os resultados indicam que as correções simuladas resolveram os problemas identificados nos respectivos cenários.

## 7. Conclusão

Com base nos resultados da execução simulada, o projeto apresentou resultado final positivo.

Foram elaborados 10 casos de teste, contemplando 17 cenários. Na execução inicial, 13 cenários foram aprovados e quatro apresentaram falhas.

Os quatro defeitos identificados foram registrados em Bug Reports, tiveram suas correções simuladas e passaram pelos respectivos retestes, todos com resultado PASS.

Dessa forma, os 17 cenários apresentaram resultado final aprovado, considerando as correções simuladas e os retestes documentados.

**Limitações:** os testes foram realizados de forma simulada, para fins de treinamento. A cobertura da plataforma iOS permanece pendente de validação documentada.
