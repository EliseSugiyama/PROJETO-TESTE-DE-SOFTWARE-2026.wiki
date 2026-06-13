# Teste de API 2 — Implementação no Postman
## Endpoint
`PUT {{baseURL}}/api/usuario/atualizar/:id`
## Configuração Padrão da Requisição
### Headers
| Key | Value |
| :---: | :---: |
| Content-Type | application/json |
| Authorization | Bearer {{token}} |
## Caso de Teste 01 — Dados Atualizados
### Requisição 
****Method:**** `PUT`
****URL:**** `{{baseUrl}}/api/usuario/atualizar/{{idEXISTENTE}}
### Testes (Postman - Teste)
```javascript
pm.test("Status code deve ser 200", function() {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de Sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.sucesso).to.eql(true);
});
``` 
## Caso de Teste 02 — Nome Vazio
### Requisição 
****Method:**** `PUT`
****URL:**** `{{baseUrl}}/api/usuario/atualizar/{{idEXISTENTE}}
### Testes (Postman - Teste)
```javascript
pm.test("Status code deve ser 200", function() {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de Sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.sucesso).to.eql(true);
});
```

## Caso de Teste 03 — Subtitulo Vazio
### Requisição 
****Method:**** `PUT`
****URL:**** `{{baseUrl}}/api/usuario/atualizar/{{idEXISTENTE}}
### Testes (Postman - Teste)
```javascript
pm.test("Status code deve ser 200", function() {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de Sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.sucesso).to.eql(true);
});
```
## Caso de Teste 04 — Sem Coluna Nome
### Requisição 
****Method:**** `PUT`
****URL:**** `{{baseUrl}}/api/usuario/atualizar/{{idEXISTENTE}}
### Testes (Postman - Teste)
```javascript
pm.test("Status code deve ser 500", function() {
    pm.response.to.have.status(500);
});

pm.test("Mensagem de Erro", function(){
    var json = pm.response.json();
    pm.expect(json.erro).to.eql("Column 'nome' cannot be null");
});
```

## Como Executar
1. Abrir o Postman e criar uma nova ****Collection**** chamada `FamilyCare - Testes de API`.
2. Configurar as variáveis de ambiente (`baseUrl`, `token`).
3. Criar uma requisição do tipo `PUT` para cada caso de teste acima.
4. Colar os códigos acima em `Scripts` em suas respectivas requisições.
5. Executar cada requisição. 