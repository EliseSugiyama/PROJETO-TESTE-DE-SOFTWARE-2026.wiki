# Pergunta 7 - Implementação no Postman
## Configuração da requisição
### Método
POST
### URL 
`http://localhost:3000/api/usuario/cadastrar`
#### Caso de Teste CT1 – Cadastro com dados válidos
Body
```
{
  "nome": "Tiago",
  "email": "tiago@email.com",
  "senha": "123456"
}
```
Scripts de Teste
```
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Usuário criado com sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.nome).to.eql("Tiago");
});
```
#### CT2 – Sem nome
```
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```
#### CT3 – Sem email
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
#### CT4 – Sem senha
```
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```
#### CT5 – Senha menor que 6 caracteres
```
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```
