# Implementação do Teste no Postman



## Endpoint



POST http://localhost:8080/consultas



## Configuração da Requisição



### Headers



| Key          | Value            |


| Content-Type | application/json |



---



## Caso de Teste 01 — Responsável informado



### Body



```json

{

  "usuario_id": 1,

  "titulo": "Consulta Cardiologista",

  "tipo": "Consulta",

  "data_consulta": "2026-12-20",

  "horario": "14:00",

  "responsavel": "Filho"

}

```



### Tests



```javascript

pm.test("Status code deve ser 201", function () {

    pm.response.to.have.status(201);

});



pm.test("Consulta criada com sucesso", function () {

    var json = pm.response.json();

    pm.expect(json.mensagem).to.eql("Consulta criada com sucesso.");

});

```



---



## Caso de Teste 02 — Responsável ausente



### Body



```json

{

  "usuario_id": 1,

  "titulo": "Consulta Cardiologista",

  "tipo": "Consulta",

  "data_consulta": "2026-12-20",

  "horario": "14:00"

}

```



### Tests



```javascript

pm.test("Status code deve ser 201", function () {

    pm.response.to.have.status(201);

});



pm.test("Consulta criada com sucesso", function () {

    var json = pm.response.json();

    pm.expect(json.mensagem).to.eql("Consulta criada com sucesso.");

});

```



---



## Caso de Teste 03 — Responsável vazio



### Body



```json

{

  "usuario_id": 1,

  "titulo": "Consulta Cardiologista",

  "tipo": "Consulta",

  "data_consulta": "2026-12-20",

  "horario": "14:00",

  "responsavel": ""

}

```



### Tests



```javascript

pm.test("Status code deve ser 201", function () {

    pm.response.to.have.status(201);

});



pm.test("Consulta criada com sucesso", function () {

    var json = pm.response.json();

    pm.expect(json.mensagem).to.eql("Consulta criada com sucesso.");

});

```