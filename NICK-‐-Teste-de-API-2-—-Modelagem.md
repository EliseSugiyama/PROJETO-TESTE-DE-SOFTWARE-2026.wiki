# Teste de API 2 — Modelagem
 
## Endpoint testado
 
`PUT /consultas/:id`
 
## Técnica aplicada: Análise de Valor Limite
 
O endpoint de edição de consulta (RF2) possui o campo `dataConsulta`, que deve aceitar datas futuras. A técnica de Análise de Valor Limite foca nos pontos críticos nas fronteiras entre partições válidas e inválidas — neste caso, a data de hoje como limite entre datas passadas (inválidas) e futuras (válidas).
 
---
 
## Análise de Valor Limite — Campo `dataConsulta`
 
**Regra de negócio:** A data da consulta deve ser uma data futura (maior que a data atual).
 
**Data de referência para os testes:** 12/06/2026
 
| Índice | Valor de Limite          | Descrição                              | Resultado Esperado               |
|--------|--------------------------|----------------------------------------|----------------------------------|
| L1     | 11/06/2026 (dia anterior)| Data passada — abaixo do limite        | Erro: data deve ser futura       |
| L2     | 12/06/2026 (hoje)        | Data atual — no limite inferior        | Erro: data deve ser futura       |
| L3     | 13/06/2026 (dia seguinte)| Data futura válida — acima do limite   | Consulta atualizada com sucesso  |
| L4     | Data em formato inválido | Formato incorreto (não é data)         | Erro: formato de data inválido   |
| L5     | Campo ausente            | `dataConsulta` não enviado no body     | Erro: campo obrigatório          |
 
---
 
## Casos de Teste Derivados
 
### CT01 — L1: Data passada (abaixo do limite)
 
```json
PUT /consultas/1
 
{
  "dataConsulta": "2026-06-11",
  "horario": "14:00",
  "especialidade": "Cardiologia",
  "nomeMedico": "Dr. Carlos Lima"
}
```
 
**Resultado esperado:** `400 Bad Request` — Data deve ser futura
 
---
 
### CT02 — L2: Data atual (no limite)
 
```json
PUT /consultas/1
 
{
  "dataConsulta": "2026-06-12",
  "horario": "14:00",
  "especialidade": "Cardiologia",
  "nomeMedico": "Dr. Carlos Lima"
}
```
 
**Resultado esperado:** `400 Bad Request` — Data deve ser futura
 
---
 
### CT03 — L3: Data futura válida (acima do limite)
 
```json
PUT /consultas/1
 
{
  "dataConsulta": "2026-06-13",
  "horario": "14:00",
  "especialidade": "Cardiologia",
  "nomeMedico": "Dr. Carlos Lima"
}
```
 
**Resultado esperado:** `200 OK` — Consulta atualizada com sucesso
 
---
 
### CT04 — L4: Formato de data inválido
 
```json
PUT /consultas/1
 
{
  "dataConsulta": "13/06/2026",
  "horario": "14:00",
  "especialidade": "Cardiologia",
  "nomeMedico": "Dr. Carlos Lima"
}
```
 
**Resultado esperado:** `400 Bad Request` — Formato de data inválido
 
---
 
### CT05 — L5: Campo `dataConsulta` ausente
 
```json
PUT /consultas/1
 
{
  "horario": "14:00",
  "especialidade": "Cardiologia",
  "nomeMedico": "Dr. Carlos Lima"
}
```
 
**Resultado esperado:** `400 Bad Request` — Campo dataConsulta é obrigatório
 