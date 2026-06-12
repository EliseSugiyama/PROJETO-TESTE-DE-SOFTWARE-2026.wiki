# Pergunta 3 – Implementação do Teste no Postman
## Configuração da Requisição
### Método
POST
URL
http://localhost:3000/api/consulta/criar

#### Caso de Teste CT1 – Consulta com todos os campos
Body
```
{
"usuario_id": 1,
"titulo": "Consulta com ortopedista",
"tipo": "Consulta",
"data_consulta": "2026-06-15",
"horario": "16:40",
"medico_local": "HRAM",
"responsavel": "pai",
"tem_pendencias": false
}
```
Scripts de Teste
```
pm.test("Status code deve ser 201", function () {
pm.response.to.have.status(201);
});
pm.test("Consulta criada com sucesso", function () {
const json = pm.response.json();
pm.expect(json.mensagem).to.eql("Consulta criada com sucesso.");
});
```
***
#### Casos CT2, CT3, CT4 e CT5
script CT2
```
pm.test("Status code deve ser 201", function () {
pm.response.to.have.status(201);
});
```
script CT2, CT3, CT4, CT5
```
pm.test("Status code deve ser 400", function () {
pm.response.to.have.status(400);
});
pm.test("Mensagem de erro presente", function () {
const json = pm.response.json();
pm.expect(json.erro).to.exist;
});
```
