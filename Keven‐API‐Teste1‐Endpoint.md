# Pergunta 2 – Documentação do Endpoint

**Aluno:** Keven Régio

## Endpoint
POST /api/usuario/cadastrar

## Descrição
Responsável pelo cadastro de novos usuários no sistema FamilyCare.

## Requisição

**Headers**

| Key | Value |
|---|---|
| Content-Type | application/json |

**Body**

```json
{
  "nome": "string",
  "email": "string",
  "senha": "string (mínimo 6 caracteres)"
}
```

## Respostas

**201 – Cadastro realizado com sucesso**

```json
{
  "id_usuario": 4,
  "nome": "Lucia",
  "email": "lucia2@gmail.com"
}
```

**409 – E-mail já cadastrado**

```json
{
  "erro": "E-mail já cadastrado."
}
```