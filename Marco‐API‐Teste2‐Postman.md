# Implementação do Teste no Postman

## Endpoint

POST http://localhost:3000/api/usuario/login

## Configuração da Requisição

### Headers

| Key | Value |
|------|------|
| Content-Type | application/json |

---

## Caso de Teste 01 — Credenciais válidas

### Body

```json
{
  "email": "marco@email.com",
  "senha": "senhaCerta"
}
```

### Tests

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Login realizado com sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.sucesso).to.eql(true);
});
```

---

## Caso de Teste 02 — Senha incorreta

### Body

```json
{
  "email": "marco@email.com",
  "senha": "senhaerrada"
}
```

### Tests

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de erro de autenticação", function () {
    var json = pm.response.json();
    pm.expect(json.erro).to.eql("E-mail ou senha incorretos.");
});
```

---

## Caso de Teste 03 — Email inexistente

### Body

```json
{
  "email": "naocmarco@email.com",
  "senha": "senhaCerta"
}
```

### Tests

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de erro de autenticação", function () {
    var json = pm.response.json();
    pm.expect(json.erro).to.eql("E-mail ou senha incorretos.");
});
```

---

## Caso de Teste 04 — Email ausente

### Body

```json
{
  "senha": "123456"
}
```

### Tests

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de campos obrigatórios", function () {
    var json = pm.response.json();
    pm.expect(json.erro).to.eql("E-mail e senha são obrigatórios.");
});
```

---

## Caso de Teste 05 — Senha ausente

### Body

```json
{
  "email": "marco@email.com"
}
```

### Tests

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de campos obrigatórios", function () {
    var json = pm.response.json();
    pm.expect(json.erro).to.eql("E-mail e senha são obrigatórios.");
});
```