# Resultados da Execução — Teste de Interface 1
## Ambiente de Testes
| Item | Valor |
| :--: | :--: |
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000 |
| Data de Execução | 12/06/2026 |

***

## Evidências dos Casos de Teste
| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--: | :--: | :--: | :--: |
| CT01 | Login com credenciais válidas | Login com credenciais válidas | Pass |
| CT02 | Campo EMAIL vazio | Campo EMAIL vazio | Pass |
| CT03 | Campo SENHA vazio | Campo SENHA vazio | Pass |

***

## Arquivos de Evidência da Execução
| Arquivo | Descrição | Link |
| :--: | :-- | :--: |
| report.html | Resumo executivo da execução dos testes | [report.html](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/blob/main/PROJETO/testes-elise/report.html) |
| log.html | Log detalhado da execução dos testes | [log.html](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/blob/main/PROJETO/testes-elise/log.html) |
| output.xml | Resultado bruto da execução dos testes | [output.xml](https://github.com/EliseSugiyama/PROJETO-TESTE-DE-SOFTWARE-2026/blob/main/PROJETO/testes-elise/output.xml) |

***

## Comando de Execução Utilizado
`python -m robot teste-interface-um.robot`

***

## Resumo dos Resultados
| Total de Testes | Aprovados | Reprovados |
| :--: | :--: | :--: |
| 3 | 3 | 0 |

*** 

## Conclusão 
Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de login, sem divergências entre os resultados esperados e os resultados obtidos.