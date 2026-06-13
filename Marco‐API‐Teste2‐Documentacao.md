# Documentação da API — Login de Usuário

## Endpoint

`POST /api/usuario/login`

## Descrição

Responsável por autenticar usuários cadastrados no sistema utilizando email e senha.

---

## Requisição

### Headers

| Key | Value |
|-------|-------|
| Content-Type | application/json |

### Body

```json
{
  "email": "string",
  "senha": "string"
}
```

### Campos

| Campo | Tipo | Obrigatório | Descrição |
|---------|---------|---------|---------|
| email | string | Sim | E-mail do usuário cadastrado |
| senha | string | Sim | Senha do usuário |

---

## Respostas

### 200 — Login realizado com sucesso

```json
{
  "sucesso": true
}
```

### 401 — E-mail ou senha incorretos

```json
{
  "erro": "E-mail ou senha incorretos."
}
```

### 400 — Campos obrigatórios não informados

```json
{
  "erro": "E-mail e senha são obrigatórios."
}
```

---

## Exemplo de Requisição

```http
POST /api/usuario/login HTTP/1.1
Host: localhost:3000
Content-Type: application/json
```

```json
{
  "email": "marco@email.com",
  "senha": "senhaCerta"
}
```

---

## Exemplo de Resposta de Sucesso

```json
{
  "sucesso": true
}
```

---

## Exemplo de Resposta de Erro

```json
{
  "erro": "E-mail ou senha incorretos."
}
```