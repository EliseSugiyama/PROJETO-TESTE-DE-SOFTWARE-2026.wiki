# Teste de API 1 — Modelagem
 
## Endpoint testado
 
`PUT /consultas/:id/status`
 
## Técnica aplicada: Particionamento de Equivalência
 
O endpoint de alteração de status da consulta (RF3) aceita um campo `status` com valores pré-definidos. A técnica de particionamento de equivalência permite identificar classes de entrada válidas e inválidas, reduzindo o número de casos de teste sem perder cobertura.
 
---
 
## Partições de Equivalência — Campo `status`
 
| Índice | Partição           | Descrição                                                              | Resultado Esperado              |
|--------|--------------------|------------------------------------------------------------------------|---------------------------------|
| P1     | Status válido      | Valor pertencente ao conjunto permitido: `agendada`, `confirmada`, `cancelada`, `realizada` | Status atualizado com sucesso   |
| P2     | Status inválido    | Valor fora do conjunto permitido (ex: `"pendente"`, `"em_andamento"`) | Erro: status inválido           |
| P3     | Status ausente     | Campo `status` não enviado no body da requisição                       | Erro: campo obrigatório         |
| P4     | ID de consulta inválido | ID informado na URL não existe no sistema                         | Erro: consulta não encontrada   |
 
---
 
## Casos de Teste Derivados
 
### CT01 — Partição P1: Status válido (`confirmada`)
 
```json
PUT /consultas/1/status
 
{
  "status": "confirmada"
}
```
 
**Resultado esperado:** `200 OK` — Status atualizado com sucesso
 
---
 
### CT02 — Partição P1: Status válido (`cancelada`)
 
```json
PUT /consultas/1/status
 
{
  "status": "cancelada"
}
```
 
**Resultado esperado:** `200 OK` — Status atualizado com sucesso
 
---
 
### CT03 — Partição P2: Status inválido
 
```json
PUT /consultas/1/status
 
{
  "status": "em_andamento"
}
```
 
**Resultado esperado:** `400 Bad Request` — Status inválido
 
---
 
### CT04 — Partição P3: Status ausente
 
```json
PUT /consultas/1/status
 
{}
```
 
**Resultado esperado:** `400 Bad Request` — Campo status é obrigatório
 
---
 
### CT05 — Partição P4: ID de consulta inexistente
 
```json
PUT /consultas/99999/status
 
{
  "status": "confirmada"
}
```
 
**Resultado esperado:** `404 Not Found` — Consulta não encontrada