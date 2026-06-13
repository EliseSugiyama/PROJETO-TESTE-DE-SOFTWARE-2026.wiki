# Pergunta 6 – Documentação do Endpoint

**Aluno:** Keven Régio

## Endpoint
PUT /api/usuario/atualizar/:id

## Descrição
Responsável pela atualização dos dados do perfil de um usuário no sistema FamilyCare.

## Requisição

**Headers**

| Key | Value |
|---|---|
| Content-Type | application/json |

**Parâmetro de URL**

| Parâmetro | Tipo | Descrição |
|---|---|---|
| id | number | ID do usuário a ser atualizado |

**Body**

```json
{
  "nome": "string",
  "funcao_subtitulo": "string"
}
```

## Respostas

**200 – Perfil atualizado com sucesso**

```json
{
  "sucesso": true
}
```

**400 – Dados inválidos**

```json
{
  "erro": "Preencha todos os campos."
}
```

**404 – Usuário não encontrado**

```json
{
  "erro": "Usuário não encontrado."
}
```