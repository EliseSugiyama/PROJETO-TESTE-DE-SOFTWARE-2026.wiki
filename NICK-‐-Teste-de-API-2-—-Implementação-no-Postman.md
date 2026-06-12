# Teste de API 2 — Implementação no Postman
 
## Endpoint
 
`PUT http://localhost:3000/consultas/:id`
 
---
 
## Configuração padrão da requisição
 
### Headers
 
| Key           | Value              |
|---------------|--------------------|
| Content-Type  | application/json   |
| Authorization | Bearer `{{token}}` |
 
### Variáveis de ambiente recomendadas (Postman Environment)
 
| Variável     | Valor exemplo           |
|--------------|-------------------------|
| `baseUrl`    | `http://localhost:3000` |
| `token`      | `seu_token_jwt_aqui`    |
| `consultaId` | `1`                     |
 
---
 
## Caso de Teste 01 — Data passada (L1)
 
### Requisição
 
**Method:** `PUT`
**URL:** `{{baseUrl}}/consultas/1`
 
**Body (raw JSON):**
```json
{
  "dataConsulta": "2026-06-11",
  "horario": "14:00",
  "especialidade": "Cardiologia",
  "nomeMedico": "Dr. Carlos Lima"
}
```
 
### Testes (aba Tests no Postman)
 
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
 
pm.test("Mensagem de data passada", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Data deve ser futura");
});
 
pm.test("Código de erro correto", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("DATA_PASSADA");
});
```
 
---
 
## Caso de Teste 02 — Data atual (L2)
 
**Body (raw JSON):**
```json
{
  "dataConsulta": "2026-06-12",
  "horario": "14:00",
  "especialidade": "Cardiologia",
  "nomeMedico": "Dr. Carlos Lima"
}
```
 
### Testes (aba Tests no Postman)
 
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
 
pm.test("Data atual deve ser rejeitada como futura", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Data deve ser futura");
});
```
 
---
 
## Caso de Teste 03 — Data futura válida (L3)
 
**Body (raw JSON):**
```json
{
  "dataConsulta": "2026-06-13",
  "horario": "14:00",
  "especialidade": "Cardiologia",
  "nomeMedico": "Dr. Carlos Lima"
}
```
 
### Testes (aba Tests no Postman)
 
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
 
pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Consulta atualizada com sucesso");
});
 
pm.test("Data salva corretamente", function () {
    var json = pm.response.json();
    pm.expect(json.dados.dataConsulta).to.eql("2026-06-13");
});
```
 
---
 
## Caso de Teste 04 — Formato de data inválido (L4)
 
**Body (raw JSON):**
```json
{
  "dataConsulta": "13/06/2026",
  "horario": "14:00",
  "especialidade": "Cardiologia",
  "nomeMedico": "Dr. Carlos Lima"
}
```
 
### Testes (aba Tests no Postman)
 
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
 
pm.test("Mensagem de formato inválido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Formato de data inválido. Use YYYY-MM-DD");
});
```
 
---
 
## Caso de Teste 05 — Campo `dataConsulta` ausente (L5)
 
**Body (raw JSON):**
```json
{
  "horario": "14:00",
  "especialidade": "Cardiologia",
  "nomeMedico": "Dr. Carlos Lima"
}
```
 
### Testes (aba Tests no Postman)
 
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
 
pm.test("Mensagem de campo obrigatório", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Campo dataConsulta é obrigatório");
});
```
 
---
 
## Como executar
 
1. Na Collection `FamilyCare - Testes de API`, criar uma pasta chamada `Teste 2 — Editar Consulta`.
2. Criar uma requisição `PUT` para `{{baseUrl}}/consultas/1` para cada caso de teste.
3. Colar os scripts na aba **Tests** de cada requisição.
4. Executar os casos via **Collection Runner** ou individualmente.
 