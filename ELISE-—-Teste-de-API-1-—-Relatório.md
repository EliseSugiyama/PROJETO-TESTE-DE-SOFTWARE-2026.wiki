# Teste de API 1 — Relatório de Execução
## Endpoint testado
`DELETE /api/consulta/:id`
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
### CT01 — Consulta Deletada
| Campo | Valor |
| :---: | :---: |
| Resultado Esperado | 204 — No Content |
| Resultado Obtido | 204 — No Content | 
| Status | ****Aprovado**** |

### Evidência
<img width="1437" height="513" alt="deletar_consulta_sucesso" src="https://github.com/user-attachments/assets/d3c9d735-e708-47c8-b137-77a1ecd4e167" />

### CT02 — Consulta Deletada
| Campo | Valor |
| :---: | :---: |
| Resultado Esperado | 404 — Not Found |
| Resultado Obtido | 404  — Not Found | 
| Status | ****Aprovado**** |

### Evidência 
<img width="1436" height="536" alt="deletar_consulta_nao_encontrada" src="https://github.com/user-attachments/assets/e29a7459-92fc-4a9f-9b65-d1cbb2f921e7" />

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