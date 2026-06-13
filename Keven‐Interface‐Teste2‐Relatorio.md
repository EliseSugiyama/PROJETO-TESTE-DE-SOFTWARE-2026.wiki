# Pergunta 14 – Relatório do Teste de Interface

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

python -m robot perfil.robot

## Resultados

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 – Dados válidos | alerta com mensagem "Perfil atualizado com sucesso!" | Aprovado |
| CT02 – Nome vazio | aviso indicando campo com mensagem: "Preencha este campo." | Aprovado |

## Resumo

| Total | Aprovados | Reprovados |
|---|---|---|
| 2 | 2 | 0 |

## Arquivos de evidência

| Arquivo | Descrição | Link |
|---|---|---|
| report.html | Resumo executivo da execução | [abrir report.html](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/blob/main/testes/keven/perfil/report.html) |
| log.html | Log detalhado da execução | [abrir log.html](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/blob/main/testes/keven/perfil/log.html) |
| output.xml | Resultado bruto da execução | [abrir output.xml](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/blob/main/testes/keven/perfil/output.xml) |

## Conclusão
Os testes automatizados da tela de configuração, ao tentar atualizar dados de perfil, executados com Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado, sem divergências entre os resultados esperados e os resultados obtidos.