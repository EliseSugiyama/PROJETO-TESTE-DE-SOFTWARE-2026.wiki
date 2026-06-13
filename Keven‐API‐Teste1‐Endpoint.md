# Pergunta 2 – Documentação do Endpoint

**Aluno:** Keven Régio

## Endpoint
POST /api/usuario/login

## Descrição
Responsável pela autenticação de usuários no sistema FamilyCare.

## Requisição

**Headers**

| Key | Value |
|---|---|
| Content-Type | application/json |

**Body**

```json
{
  "email": "string",
  "senha": "string"
}
```

## Respostas

**200 – Login realizado com sucesso**

```json
{
  "sucesso": true,
  "usuario": {
    "id_usuario": 2,
    "nome": "lucia Costa",
    "email": "lucia@gmail.com",
    "funcao_subtitulo": "FamilyCare"
  }
}
```

**401 – Credenciais inválidas**

```json
{
  "erro": "E-mail ou senha incorretos."
}
```