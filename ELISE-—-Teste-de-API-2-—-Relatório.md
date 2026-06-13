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
<img width="1201" height="498" alt="atualiza_dados" src="https://github.com/user-attachments/assets/a9e9e7ec-a8a6-4a13-9fda-e0b6a3b211d5" />

***

<img width="1201" height="498" alt="atualiza_dados_2" src="https://github.com/user-attachments/assets/6e12381c-20f0-4181-827f-6ce0037a4c2c" />

***

### CT02 — Nome Vazio
| Campo | Valor |
| :---: | :---: |
| Resultado Esperado | 200 — OK |
| Resultado Obtido | 200  — OK | 
| Status | ****Aprovado**** |

### Evidência 
<img width="1167" height="513" alt="nome_vazio" src="https://github.com/user-attachments/assets/0f782ec8-4645-4621-a1f6-9f5b5a9b367e" />

***

<img width="1167" height="504" alt="nome_vazio_2" src="https://github.com/user-attachments/assets/53251995-f1d6-47cb-a9b0-b37a55a868e4" />

***

### CT03 — Subtitulo Vazio
| Campo | Valor |
| :---: | :---: |
| Resultado Esperado | 200 — OK |
| Resultado Obtido | 200  — OK | 
| Status | ****Aprovado**** |

### Evidência 
<img width="1201" height="514" alt="subtitulo_vazio" src="https://github.com/user-attachments/assets/cb3be873-abcf-4da1-adb5-8ed46ffbe2d5" />

***

<img width="1198" height="527" alt="subtitulo_vazio_2" src="https://github.com/user-attachments/assets/d476bc62-7579-457b-983f-43fd2b41826c" />

***

### CT04 — Sem Coluna Nome
| Campo | Valor |
| :---: | :---: |
| Resultado Esperado | 500 — Internal Server Error |
| Resultado Obtido | 500  — Internal Server Error | 
| Status | ****Aprovado**** |

### Evidência 
<img width="1198" height="515" alt="sem_coluna_nome" src="https://github.com/user-attachments/assets/25b1592b-5fff-4ce4-9f3f-cce1381acfd4" />

***

<img width="1198" height="515" alt="sem_coluna_nome_2" src="https://github.com/user-attachments/assets/03357328-578b-487a-8192-0bcfbd95d120" />

***

## Resumo dos Resultados
| Total de Testes | Aprovados | Reprovados |
| :---: | :---: | :---: |
| 4 | 4 | 0 |

***

## Conclusão 
Os testes executados para o endpoint `PUT /api/usuario/atualizar/:id` apresentaram conformidade com o comportamento esperado. Todas as partições de equivalência foram cobertas — tanto os casos válidos (alteração de dados bem sucedida) quanto os inválidos (falha na requisição) — sem divergências entre resultado esperado e resultado obtido.