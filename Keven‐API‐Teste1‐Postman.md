# Pergunta 3 – Implementação no Postman

**Aluno:** Keven Régio

## Endpoint
POST http://localhost:3000/api/usuario/login

## Configuração

| Key | Value |
|---|---|
| Content-Type | application/json |

**Autenticação:** Não aplicável.

## CT01 – Login válido

**Body:**
```json
{
  "email": "lucia2@gmail.com",
  "senha": "123456"
}
```

**Script (Tests):**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
```

## CT02 – Senha incorreta

**Body:**
```json
{
  "email": "lucia2@gmail.com",
  "senha": "senhaerrada"
}
```

**Script (Tests):**
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});
```

## CT03 – Email não cadastrado

**Body:**
```json
{
  "email": "naoexiste@gmail.com",
  "senha": "123456"
}
```

**Script (Tests):**
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});
```