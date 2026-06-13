# Pergunta 11 – Relatório do Teste de Interface

**Aluno:** Keven Régio

## Ambiente de testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework 7.4.2 |
| Biblioteca | SeleniumLibrary 6.9.0 |
| Navegador | Google Chrome |
| Ambiente | Local (localhost) |
| URL | http://localhost:3000 |
| Data de execução | 12/06/2026 |

## Comando de execução

python -m robot login.robot

## Resultados

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 – Login com credenciais válidas | Redirecionado para o painel | Redirecionado para o painel | ✅ Aprovado |
| CT02 – Login com senha incorreta | Alert de erro exibido | Alert de erro exibido | ✅ Aprovado |
| CT03 – Login com email não cadastrado | Alert de erro exibido | Alert de erro exibido | ✅ Aprovado |

## Resumo

| Total | Aprovados | Reprovados |
|---|---|---|
| 3 | 3 | 0 |

## Arquivos de evidência

| Arquivo | Descrição | Link |
|---|---|---|
| report.html | Resumo executivo da execução | [abrir report.html](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/blob/main/testes/keven/login/report.html) |
| log.html | Log detalhado da execução | [abrir log.html](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/blob/main/testes/keven/login/log.html) |
| output.xml | Resultado bruto da execução | [abrir output.xml](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/blob/main/testes/keven/login/output.xml) |

## Conclusão
Os testes automatizados da tela de login executados com Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado, sem divergências entre os resultados esperados e os resultados obtidos.