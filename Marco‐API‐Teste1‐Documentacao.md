# Documentação da API — Cadastro de Consulta

## Endpoint

POST /consultas

## Descrição

Responsável pelo cadastro de consultas médicas no sistema.

## Requisição

### Headers

```text
Content-Type: application/json
```

### Body

```json
{
  "usuario_id": "integer",
  "titulo": "string",
  "tipo": "string",
  "data_consulta": "YYYY-MM-DD",
  "horario": "HH:mm",
  "responsavel": "string (opcional)"
}
```

## Respostas

### 201 — Consulta criada com sucesso

```json
{
  "mensagem": "Consulta criada com sucesso."
}
```

### 400 — Dados inválidos

```json
{
  "mensagem": "Dados inválidos."
}
```
