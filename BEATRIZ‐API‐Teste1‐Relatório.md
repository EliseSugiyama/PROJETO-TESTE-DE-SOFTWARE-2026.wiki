# Pergunta 4 – Relatório de Execução
### Endpoint Testado
POST /consulta/criar
### Ambiente de Testes
|Item|Valor|
|---|---|
|Ferramenta|Postman|
|Ambiente|http://localhost:3000|
|Método|POST|
|Endpoint|/api/consulta/criar|

### Resultados
|Total de testes|Aprovados|Reprovados|
|---|---|---|
|5|5|0|

***
## Conclusão
Os testes executados no endpoint de criação de consultas apresentaram comportamento compatível
com os resultados esperados. Os cenários válidos retornaram código HTTP 201 e os cenários inválidos
retornaram código HTTP 400, demonstrando a validação adequada dos campos obrigatórios da
requisição
