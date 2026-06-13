# Relatório de Execução de Testes — API de Cadastro de Consulta



## Endpoint Testado



POST /consultas



## Ambiente de Testes



* Ferramenta: Postman

* Ambiente: Local

* Base URL: http://localhost:8080

* Data de execução: 12/06/2026



---



# Casos de Teste e Evidências



## CT01 — Responsável informado



### Resultado Esperado



201 — Consulta criada com sucesso.



### Resultado Obtido



201 — Consulta criada com sucesso.



### Status






### Evidência (Response Body)



```json

{

  "mensagem": "Consulta criada com sucesso."

}

```



---



## CT02 — Responsável ausente



### Resultado Esperado



201 — Consulta criada com sucesso.



### Resultado Obtido



201 — Consulta criada com sucesso.



### Status






### Evidência (Response Body)



```json

{

  "mensagem": "Consulta criada com sucesso."

}

```



---



## CT03 — Responsável vazio



### Resultado Esperado



201 — Consulta criada com sucesso.



### Resultado Obtido



201 — Consulta criada com sucesso.



### Status






### Evidência (Response Body)



```json

{

  "mensagem": "Consulta criada com sucesso."

}

```



---



# Resumo dos Resultados



| Total de Testes | Aprovados | Reprovados |

| --------------- | --------- | ---------- |

| 3               | 3         | 0          |



---



# Conclusão



Os testes realizados no endpoint **POST /consultas** validaram o comportamento do campo **responsável** utilizando a técnica de **Particionamento de Equivalência**.



As três partições definidas (responsável informado, ausente e vazio) apresentaram o comportamento esperado pela API, retornando sucesso na criação da consulta em todos os cenários testados.



Não foram identificadas falhas ou divergências entre os resultados esperados e os resultados obtidos durante a execução dos testes.