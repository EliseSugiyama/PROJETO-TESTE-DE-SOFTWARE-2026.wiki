# Teste de API 2 — Relatório de Execução
## Endpoint testado
`PUT {{BaseUrl}}/api/usuario/atualizar/:id`
***
## Ambiente de Testes
| Item | Valor |
| :---: | :---: |
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | `http://localhost:3000` |
| Data de execução | 12/06/2026 |
| Executor | Elise Sugiyama |
***
## Casos de Teste e Evidências 
### CT01 — Dados Atualizados
| Campo | Valor |
| :---: | :---: |
| Resultado Esperado | 200 — Ok |
| Resultado Obtido | 200 — Ok | 
| Status | ****Aprovado**** |

### Evidência
<img width="1442" height="526" alt="Dados_atualizados_sucesso" src="https://github.com/user-attachments/assets/56c63cb3-aac4-4eb9-b044-51f11141aa67" />

***

<img width="1446" height="518" alt="Dados_atualizados_sucesso_2" src="https://github.com/user-attachments/assets/27a29385-1c12-41e0-b187-ca618fe25c56" />

### CT02 — Nome Vazio
| Campo | Valor |
| :---: | :---: |
| Resultado Esperado | 200 — OK |
| Resultado Obtido | 200  — OK | 
| Status | ****Aprovado**** |

### Evidência 


***

<img width="1437" height="537" alt="deletar_consulta_nao_encontrada(2)" src="https://github.com/user-attachments/assets/a891e6dd-95ce-4539-9e2c-f55f2fd66441" />

***

## Resumo dos Resultados
| Total de Testes | Aprovados | Reprovados |
| :---: | :---: | :---: |
| 4 | 4 | 0 |

***

## Conclusão 
Os testes executados para o endpoint `DELETE /consultas/:id` apresentaram conformidade com o comportamento esperado. Todas as partições de equivalência foram cobertas — tanto os casos válidos (consulta deletada com sucesso) quanto os inválidos (consulta inexistente) — sem divergências entre resultado esperado e resultado obtido.