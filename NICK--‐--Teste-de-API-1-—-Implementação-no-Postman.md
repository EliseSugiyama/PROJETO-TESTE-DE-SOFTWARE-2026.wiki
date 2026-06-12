# Teste de API 1 — Implementação no Postman
 
## Endpoint
 
`PUT http://localhost:3000/consultas/:id/status`
 
---
 
## Configuração padrão da requisição
 
### Headers
 
| Key           | Value            |
|---------------|------------------|
| Content-Type  | application/json |
| Authorization | Bearer `{{token}}` |
 
### Variáveis de ambiente recomendadas (Postman Environment)
 
| Variável    | Valor exemplo           |
|-------------|-------------------------|
| `baseUrl`   | `http://localhost:3000` |
| `token`     | `seu_token_jwt_aqui`    |
| `consultaId`| `1`                     |
 
---
 
## Caso de Teste 01 — Status válido: `confirmada`
 
### Requisição
 
**Method:** `PUT`
**URL:** `{{baseUrl}}/consultas/1/status`
 
**Body (raw JSON):**
```json
{
  "status": "confirmada"
}
```
 
### Testes (aba Tests no Postman)
 
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
 
pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Status atualizado com sucesso");
});
 
pm.test("Status atual deve ser confirmada", function () {
    var json = pm.response.json();
    pm.expect(json.dados.statusAtual).to.eql("confirmada");
});
```
 
---
 
## Caso de Teste 02 — Status válido: `cancelada`
 
### Requisição
 
**Body (raw JSON):**
```json
{
  "status": "cancelada"
}
```
 
### Testes (aba Tests no Postman)
 
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
 
pm.test("Status atual deve ser cancelada", function () {
    var json = pm.response.json();
    pm.expect(json.dados.statusAtual).to.eql("cancelada");
});
```
 
---
 
## Caso de Teste 03 — Status inválido
 
### Requisição
 
**Body (raw JSON):**
```json
{
  "status": "em_andamento"
}
```
 
### Testes (aba Tests no Postman)
 
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
 
pm.test("Mensagem de status inválido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Status inválido");
});
 
pm.test("Código de erro correto", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("STATUS_INVALIDO");
});
```
 
---
 
## Caso de Teste 04 — Campo status ausente
 
### Requisição
 
**Body (raw JSON):**
```json
{}
```
 
### Testes (aba Tests no Postman)
 
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
 
pm.test("Mensagem de campo obrigatório", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Campo status é obrigatório");
});
```
 
---
 
## Caso de Teste 05 — ID de consulta inexistente
 
### Requisição
 
**URL:** `{{baseUrl}}/consultas/99999/status`
 
**Body (raw JSON):**
```json
{
  "status": "confirmada"
}
```
 
### Testes (aba Tests no Postman)
 
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
 
pm.test("Mensagem de consulta não encontrada", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Consulta não encontrada");
});
```
 
---
 
## Como executar
 
1. Abrir o Postman e criar uma nova Collection chamada `FamilyCare - Testes de API`.
2. Configurar as variáveis de ambiente (`baseUrl`, `token`, `consultaId`).
3. Criar uma requisição do tipo `PUT` para cada caso de teste acima.
4. Colar os scripts na aba **Tests** de cada requisição.
5. Executar cada requisição individualmente ou via **Collection Runner**.