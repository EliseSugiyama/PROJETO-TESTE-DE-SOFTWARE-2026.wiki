# Pergunta 1 – Modelagem do Teste de API
## Teste de Criação de Consulta com Campos Obrigatórios
### Técnica utilizada
Particionamento de Equivalência
### Endpoint Testado
POST /api/consulta/criar
### Casos de Teste
|Caso de Teste|Partição|Descrição|Resultado Esperado|
|---|---|---|---|
|CT1|Válida|Criar consulta com todos os campos|POST 201|
|CT2|Válida|Criar consulta somente com campos obrigatórios|POST 201|
|CT3|Inválida|Criar consulta sem título|POST 400|
|CT4|Inválida|Criar consulta sem tipo|POST 400|
|CT5|Inválida|Criar consulta sem horário|POST 400|


***

#### CT1 – Consulta com todos os campos

```
{
    "usuario_id":1,
    "titulo":"Consulta com ortopedista",
    "tipo":"Consulta",
    "data_consulta":"2026-06-15",
    "horario":"16:40",
    "medico_local":"HRAM",
    "responsavel":"pai",
    "tem_pendencias":false
}

```
Resultado esperado: POST 201
***
#### CT2 – Apenas campos obrigatórios
```
{
    "usuario_id":1,
    "titulo":"Retorno com ortopedista",
    "tipo":"Retorno",
    "data_consulta":"2026-06-30",
    "horario":"11:00"
}

```
Resultado esperado: POST 201
***
#### CT3 – Sem título
```
{
    "usuario_id":1,
    "tipo":"Consulta",
    "data_consulta":"2026-06-15",
    "horario":"16:40",
    "medico_local":"HRAM",
    "responsavel":"pai",
    "tem_pendencias":false
}

```
Resultado esperado: POST 400
***
#### CT4 - Sem tipo
```
{
    "usuario_id":1,
    "titulo":"Consulta com ortopedista",
    "data_consulta":"2026-06-15",
    "horario":"16:40",
    "medico_local":"HRAM",
    "responsavel":"pai",
    "tem_pendencias":false
}
```
Resultado esperado: POST 400
***
#### CT5 - Sem horário
```
{
    "usuario_id":1,
    "titulo":"Consulta com ortopedista",
    "tipo":"Consulta",
    "data_consulta":"2026-06-15",
    "medico_local":"HRAM",
    "responsavel":"pai",
    "tem_pendencias":false
}
```
Resultado esperado: POST 400
