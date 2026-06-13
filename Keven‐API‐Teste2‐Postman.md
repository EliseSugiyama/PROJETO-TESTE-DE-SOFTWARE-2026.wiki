# Pergunta 7 – Implementação no Postman

**Aluno:** Keven Régio

## Endpoint
PUT http://localhost:3000/api/usuario/atualizar/:id

## Configuração

| Key | Value |
|---|---|
| Content-Type | application/json |

**Autenticação:** Não aplicável.

## CT01 – Dados válidos

**URL:** PUT http://localhost:3000/api/usuario/atualizar/8

**Body:**
```json
{
  "nome": "Keven",
  "funcao_subtitulo": "FamilyCare"
}
```

**Script (Tests):**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
```

## CT02 – Nome vazio

**URL:** PUT http://localhost:3000/api/usuario/atualizar/8

**Body:**
```json
{
  "nome": "",
  "funcao_subtitulo": "FamilyCare"
}
```

**Script (Tests):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```

## CT03 – Usuário inexistente

**URL:** PUT http://localhost:3000/api/usuario/atualizar/9999

**Body:**
```json
{
  "nome": "Keven",
  "funcao_subtitulo": "FamilyCare"
}
```

**Script (Tests):**
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
```