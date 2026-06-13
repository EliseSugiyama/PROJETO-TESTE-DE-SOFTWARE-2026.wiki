# Teste de API 1 — Implementação no Postman
## Endpoint
`DELETE {{baseUrl}}/api/consulta/:id`
## Configuração Padrão da Requisição
### Headers
| Key | Value |
| :---: | :---: |
| Content-Type | application/json |
| Authorization | Bearer {{token}} |
## Caso de Teste 01 — Consulta Deletada
### Requisição 
****Method:**** `DELETE`
****URL:**** `{{baseUrl}}/api/consulta/{{idEXISTENTE}}
### Testes (Postman - Teste)
```javascript
pm.test("Status code deve ser 204", function() {
    pm.response.to.have.status(204);
});

pm.test("Body vazio", function () {
pm.expect(pm.response.text()).to.eql("");
});
``` 
## Caso de Teste 02 — Consulta Não Encontrada
### Requisição 
****Method:**** `DELETE`
****URL:**** {{baseUrl}}/api/consulta/{{idINEXISTENTE}}
### Testes (Postman - Teste)
```javascript
pm.test("Status code deve ser 404", function() {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de erro", function () {
    var json = pm.response.json();
    pm.expect(json.erro).to.eql("Consulta não encontrada.");
});
``` 

## Como Executar
1. Abrir o Postman e criar uma nova ****Collection**** chamada `FamilyCare - Testes de API`.
2. Configurar as variáveis de ambiente (`baseUrl`, `token`).
3. Criar uma requisição do tipo `DELETE` para cada caso de teste acima.
4. Colar os códigos acima em `Scripts` em suas respectivas requisições.
5. Executar cada requisição. 