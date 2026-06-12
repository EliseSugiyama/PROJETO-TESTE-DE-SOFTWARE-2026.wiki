# Pergunta 3 – Implementação no Postman

**Aluno:** Keven Régio

## Endpoint
POST http://localhost:3000/api/usuario/cadastrar

## Configuração

| Key | Value |
|---|---|
| Content-Type | application/json |

**Autenticação:** Não aplicável.

## CT01 – Dados válidos

**Body:**
```json
{
  "nome": "Lucia",
  "email": "lucia2@gmail.com",
  "senha": "123456"
}
```

**Script (Tests):**
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
```

## CT02 – Email inválido

**Body:**
```json
{
  "nome": "Vic",
  "email": "vic2gmail.com",
  "senha": "123456"
}
```

**Script (Tests):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```

## CT03 – Senha curta

**Body:**
```json
{
  "nome": "Lucia",
  "email": "lucia3@gmail.com",
  "senha": "123"
}
```

**Script (Tests):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```